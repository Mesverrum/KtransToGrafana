# Alloy Relabeling: Alignment Contract & Gotchas (for Devs & LLM Agents)

`config.alloy.sample` aligns ktranslate's OTLP SNMP output **in place** to the Grafana Cloud SNMP integration (`snmp_exporter`) contract. This lets dashboards, alerts, and queries work consistently whether the collector is ktranslate or `snmp_exporter`, without double-billing active series. For a higher-level comparison of discovery, filtering, MIB coverage, and available data between the two collectors, see [docs/snmp-integration-vs-ktranslate.md](snmp-integration-vs-ktranslate.md).

> **Breaking change from earlier KtransToGrafana releases:** ktranslate SNMP metrics are no longer emitted as `kentik_snmp_*` gauges with `device_name` / `if_interface_name` and `* 8 / 60` math. They are aligned in Alloy to existing Prometheus / Grafana Cloud SNMP patterns (cumulative counters with `rate()`, `snmp_target` / `instance` / `job`, `ifName` / `ifAlias` / `ifDescr` / `ifIndex`, and `snmp_*` for vendor metrics).

---

## Metric & label contract

| Signal | Ktranslate OTLP input | Aligned Prometheus output | Notes |
|---|---|---|---|
| Poll status | `kentik.snmp.PollingStatus` | `up` | `PollingHealth` / `PollingHealthReason` stripped so `up` stays 1 series per device |
| Uptime | `kentik.snmp.Uptime` | `sysUpTime` | Timeticks (1/100s) |
| Interface state | `kentik.snmp.if_OperStatus`, `if_AdminStatus` | `ifOperStatus`, `ifAdminStatus` | Numeric (`1` = up, `2` = down) |
| Interface counters | `kentik.snmp.ifHC{In,Out}{Octets,UcastPkts,MulticastPkts,BroadcastPkts}`, `if{In,Out}{Errors,Discards}` | Unprefixed (`ifHCInOctets`, `ifInErrors`, …) | Delta gauge → cumulative counter (`rate()` works; no `_total` suffix) |
| Vendor & computed SNMP | `kentik.snmp.CPU`, `MemoryUtilization`, `tBgpPeerNgConnState`, `tmnxHwOperState`, … | `snmp_<Name>` (`snmp_CPU`, `snmp_MemoryUtilization`, …) | `kentik.` stripped, `snmp_` kept |
| Collector health (CHF) | `kentik.ktranslate.chf.*` | Unchanged (`kentik_ktranslate_chf_*`) | Bypasses SNMP alignment |
| NetFlow / sFlow | `kentik.rollup.bytes_by_flow` | `network.io.by_flow` (`network_io_by_flow_bytes`) | Handled in `preprocessing`; bypasses SNMP alignment |

**Standard labels after alignment:**
- Device identity: `job="integrations/snmp/<device>"`, `job_snmp="integrations/snmp"`, `instance="<device>"`, `snmp_target="<device>"`, `snmp_group="<group>"`, `collector="ktranslate"`
- Interface identity: `ifName`, `ifAlias`, `ifDescr`, `ifIndex`
- Preserved metadata: `if_Speed`, `if_Type`, `if_PhysAddress`, `SysDescr`, `SysName`, `SysLocation`, `SysContact`, `SysObjectID`, `instrumentation_name`, `tags_kentik_model`, `src_addr`, `deployment_host`, plus vendor table index labels (`Index`, `peer_as`, `peer_group`, `hw_name`, `hw_class`, etc.).

---

## Gotchas (read before editing `config.alloy.sample` or writing OTTL)

### 1. OTLP metric names use dots, Prometheus uses underscores
ktranslate sends **`kentik.snmp.CPU`** (dots) over OTLP gRPC. Prometheus / Mimir only converts `.` to `_` (`kentik_snmp_CPU`) *after* Alloy exports it.
- **Trap:** Writing `IsMatch(metric.name, "kentik_snmp_.*")` in `otelcol.processor.transform` or `otelcol.processor.filter` **silently matches zero metrics**.
- **Fix:** Match `^kentik[.]snmp[.].*` (or `^kentik[._]snmp[._].*` if an upstream might send either).
- **Same trap on attribute keys:** OTLP attribute keys can arrive dotted (`tags.snmp_group`, `mib.name`, `mib.table`) even though they show up underscored (`tags_snmp_group`, `mib_name`, `mib_table`) in Grafana Explore. Handle both forms when reading or deleting keys.

### 2. `job` and `instance` come from OTLP resource attributes, not datapoint attributes
Setting `datapoint.attributes["job"]` or `datapoint.attributes["instance"]` in OTTL does **not** override Prometheus `job` / `instance` — OTLP ingest derives them from `resource.attributes["service.name"]` and `resource.attributes["service.instance.id"]`.
- **Trap:** One ktranslate poller container exports all devices in its group under a single OTLP resource (`service.name = ktranslate-snmp-<group>`). You cannot set per-device `service.name` directly on the resource without splitting it first.
- **Fix:** Run `otelcol.processor.groupbyattrs` with `keys = ["device_name"]` *before* setting `resource.attributes["service.name"] = Concat(["integrations/snmp/", resource.attributes["device_name"]], "")` and `resource.attributes["service.instance.id"] = resource.attributes["device_name"]`, then delete `resource.attributes["device_name"]`.
- **Order matters:** Do **not** delete `datapoint.attributes["device_name"]` before `groupbyattrs` runs, or the split fails silently.

### 3. Never pass non-SNMP metrics through `groupbyattrs` on `device_name`
Flow (`network.io.by_flow`), ktranslate CHF health metrics, and any other OTLP metrics do not have SNMP per-device semantics.
- **Fix:** Split `preprocessing` output with two mutually exclusive `otelcol.processor.filter` blocks (`non_ktrans_snmp` and `ktrans_snmp_only`) so only `^kentik[.]snmp[.].*` enters the `groupbyattrs` + `deltatocumulative` branch.

### 4. Delta gauges → cumulative counters without `_total`
ktranslate sends interface octets, packets, errors, and discards as per-poll **delta gauges** (bytes/packets since the previous 60s poll). Stock `snmp_exporter` sends **cumulative counters** without a `_total` suffix (`ifHCInOctets`, not `ifHCInOctets_total`).
- **Trap A:** Running `rate()` on raw ktranslate delta gauges produces garbage (near-zero or sawtooth).
- **Trap B:** Converting delta gauges to monotonic OTLP Sums via `convert_gauge_to_sum("delta", true)` + `otelcol.processor.deltatocumulative` makes Grafana Cloud / Mimir append `_total` on ingest (`ifHCInOctets_total`), breaking dashboard/alert parity with `snmp_exporter`.
- **Fix:** Chain three steps for counter metrics:
  1. `convert_gauge_to_sum("delta", true)`
  2. `otelcol.processor.deltatocumulative` (`max_stale = "10m"`)
  3. `convert_sum_to_gauge()`
  PromQL `rate()` and `increase()` work identically on the resulting cumulative gauge, and the metric name stays `ifHCInOctets` (no `_total`).
- **Caveat:** `deltatocumulative` accumulates in Alloy memory from 0 after each Alloy restart. Always compare `collector="ktranslate"` and `collector="snmp_exporter"` using `rate()` or `increase()`, never raw counter values.

### 5. `--stability.level=experimental` is mandatory
`otelcol.processor.deltatocumulative` is an `experimental` component in Alloy.
- **Trap:** Running Alloy without `--stability.level=experimental` causes startup and `alloy validate` to fail immediately.
- Both `compose-base.yaml.sample` and `scripts/generate-k8s.py` already pass `--stability.level=experimental`. If you run a custom Alloy deployment, make sure that flag is set.

### 6. Do not use a blanket `keep_keys` across all SNMP metrics
An explicit `keep_keys(...)` on datapoint attributes works for pure IF-MIB series, but **destroys** vendor table index labels (`Index`, `peer_as`, `peer_group`, `hw_name`, `hw_class`, etc.) on BGP, hardware, and sensor metrics — causing duplicate-series collisions and broken panels.
- **Fix:** Use targeted `delete_key(...)` for known ktranslate wrapper attributes, and scope `PollingHealth` / `PollingHealthReason` deletion with `where metric.name == "up"`.

### 7. OTTL statement order, River quoting, and `alloy validate`
- **Sequential execution:** Statements in a `statements = [...]` block run top to bottom. Never `set()` a key and then `delete_key()` it later in the same block.
- **River raw strings:** Wrap OTTL statements in backticks (`` `...` ``) so inner double quotes and regexes don't collide. Prefer `[.]` over `\\.` for literal dots to avoid escape-layer ambiguity.
- **`alloy validate` deprecation check:** Newer Alloy builds treat `env("VAR")` as a validation error in `alloy validate` (even though runtime still accepts it). When validating locally, test with `sys.env("VAR")` or pass `--stability.level=experimental`.

### 8. Interface coverage difference vs `snmp_exporter`
Stock `snmp_exporter` (`if_mib`) walks every row in `ifTable` / `ifXTable` (including unused/admin-down ports). ktranslate only exports interfaces that pass its profile / poll filters (e.g., ~43 active interfaces vs ~322 total IF-MIB rows on the 5-node SR Linux lab). This is expected collector behavior, not a relabeling bug.
