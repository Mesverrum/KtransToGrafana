# Grafana Cloud OOTB SNMP Integration vs. Ktranslate

[← back to README](../README.md)

This repo aligns ktranslate's SNMP output in Alloy to match the Grafana Cloud out-of-the-box (OOTB) SNMP integration (`prometheus.exporter.snmp` / `snmp_exporter`). Even with aligned metric and label names, the two collectors work differently under the hood and produce different slices of data. This guide documents those differences from a user and data perspective.

For the exact OTLP-to-Prometheus rename table and Alloy OTTL rules, see [docs/alloy-relabeling-gotchas.md](alloy-relabeling-gotchas.md).

---

## At a glance

| Area | OOTB Grafana SNMP (`snmp_exporter`) | Ktranslate (this repo + Alloy alignment) |
|---|---|---|
| **Collector model** | Prometheus pull (`prometheus.exporter.snmp` + `prometheus.scrape` in Alloy) | Push over OTLP gRPC (`ktranslate` → Alloy → Grafana Cloud) |
| **Discovery** | Target-driven (static list, file SD, or external SD like NetBox/Consul); you manually assign `auth` and `module` per target | Built-in CIDR subnet scanner (`make discover`) that tests candidate v2c/v3 credentials, reads `sysObjectID`, and figures out automatically which profiles to use one which hardware; optional NetBox source |
| **MIB / vendor coverage** | Generated from ASN.1 MIBs via `snmp_exporter` `generator.yml` → `snmp.yml` only covers a couple dozen vendors in the default catalog | 204 curated YAML profiles (`kentik/snmp-profiles`) matched automatically by `sysObjectID` |
| **Interface filtering** | Walks every row in `ifTable` / `ifXTable` by default (including admin-down and internal ports) unless filtered in `generator.yml` or `prometheus.relabel` | Profile/collector filters drop inactive or ignored interfaces before export (significantly fewer active series per device) |
| **Computed metrics** | Raw MIB OIDs only (percentages/ratios require PromQL or recording rules) | Includes normalized/computed metrics (`snmp_CPU`, `snmp_MemoryUtilization`, `snmp_PollingHealth`, `up` from `PollingStatus`) |
| **Counter semantics** | Device's native SNMP counter value | Per-poll delta gauge converted to cumulative in Alloy (`deltatocumulative`); resets to `0` on Alloy restart |
| **Other network signals** | SNMP polling only | SNMP polling + SNMP traps + syslog + NetFlow / sFlow |
| **Collector health** | Standard Prometheus scrape metrics (`up`, `scrape_duration_seconds`, `scrape_samples_scraped`) | `up` (per device) plus ktranslate CHF/jchf metrics (`kentik_ktranslate_chf_*`) |

---

## 1. Discovery and onboarding

**OOTB Grafana SNMP integration** does not scan subnets or negotiate credentials. You tell Alloy which IPs/hostnames to scrape (statically, via `discovery.file`, or from an external source of truth), which `auth` block each target uses, and which `snmp.yml` `module`(s) to walk (`if_mib`, `cisco_wlc`, `paloalto_fw`, etc.). If you have mixed SNMPv2c communities and SNMPv3 users across an estate, you maintain that mapping outside `snmp_exporter`.

**Ktranslate** splits onboarding into a discovery step (`make discover GROUP=<name>`) and a read-only poller:
- You give discovery one or more CIDRs (`TARGETS`) and a list of candidate v2c communities and/or v3 credentials.
- Discovery sweeps the range, keeps whichever credential each device answers, reads `sysObjectID`, selects the matching vendor profile, and writes `state/devices-<group>.yaml`.
- `make discover` also unions each device's `discovered_mibs` into the poller's `global.mibs_enabled` so vendor tables start collecting without hand-editing YAML.
- NetBox is also supported as a discovery source instead of CIDR sweeps (`docs/configuration.md`).

---

## 2. Polling and filtering mechanisms

**OOTB `snmp_exporter`** filters at two stages:
1. **Build time (`generator.yml`):** You choose which OIDs to `walk`, which index tables to join via `lookups` (e.g., `ifName`, `ifAlias`), and which rows or values to drop via `overrides` and `filters`.
2. **Scrape / pipeline time (Alloy):** You can split fast vs. slow modules into separate `prometheus.scrape` blocks (different scrape intervals) and drop unwanted series or labels with `prometheus.relabel`.

Out of the box, the stock `if_mib` module walks **all** rows in `ifTable` / `ifXTable`, including admin-down ports, loopbacks, sub-interfaces, and internal management interfaces.

**Ktranslate** filters inside the collector using its YAML profiles and poller config:
- `mib_profile` and `global.mibs_enabled` control which MIB tables are polled.
- Profile rules (`oid_condition`, `drop_if_outside`, interface ignore/state filters) and `poll_time_sec` control which rows are emitted.

**Practical impact on available data:** On the same 5-node Nokia SR Linux lab, stock `snmp_exporter` (`if_mib`) emits ~322 interface rows while ktranslate emits ~43 active/filtered interfaces. That means:
- Ktranslate uses substantially fewer active series (lower Grafana Cloud metrics billing) out of the box.
- An "all interfaces including unused/admin-down ports" table will show more rows from `snmp_exporter` than from ktranslate unless you relax ktranslate's interface filters or filter `snmp_exporter` down.

---

## 3. MIB coverage: `generator.yml` vs. curated profiles

**`snmp_exporter` (`generator.yml` → `snmp.yml`):**
- Built directly from ASN.1 MIB files using the Prometheus `snmp_exporter` generator.
- Strong coverage of standard IETF MIBs (`if_mib`, `system`, `ip_mib`, `entity_mib`, etc.) and common vendor modules shipped in upstream `snmp.yml`.
- Adding a missing vendor or private table means sourcing the vendor's MIB files (plus all dependent MIBs), writing a `generator.yml` module, and running `generator generate` to produce a new `snmp.yml`.
- Metric names follow raw MIB object names (e.g., `cpmCPUTotal5minRev`, `jnxOperatingCPU`, `hrStorageUsed`), so cross-vendor dashboards need vendor-specific queries or recording rules.

**Ktranslate (`kentik/snmp-profiles`):**
- Uses curated YAML profiles matched by `sysObjectID`, covering a broad set of network, firewall, wireless, load-balancer, and UPS/PDU vendors out of the box.
- Profiles cherry-pick operational tables (CPU, memory, interfaces, BGP, hardware/fans/temps/optics, HA, wireless) and map common concepts to consistent names across vendors.
- Adding a missing OID or device is a YAML edit/PR against `kentik/snmp-profiles` (no MIB compiler required).
- Trade-off: if you need an obscure OID that is not in the curated profile, `snmp_exporter` can walk it as soon as you have the MIB, whereas ktranslate requires adding it to a profile.

---

## 4. Extra computed and normalized metrics

Ktranslate emits several normalized or computed metrics that raw `snmp_exporter` does not provide without extra PromQL or recording rules:

- **`snmp_CPU`** — normalized CPU utilization (%) across vendors that otherwise expose different OIDs.
- **`snmp_MemoryUtilization`** — normalized memory utilization (%), whereas `snmp_exporter` typically exposes raw used/free/total byte counters (`hrStorageUsed`, `ciscoMemoryPoolUsed`, etc.).
- **`snmp_PollingHealth`** and **`up`** (aligned from `kentik.snmp.PollingStatus`) — per-device poll health. In `snmp_exporter`, `up` is generated natively by Prometheus scrape status (`1` = scrape succeeded, `0` = failed).
- **Vendor/model metadata** — `tags_kentik_model` and profile-derived device metadata are attached automatically.

With Alloy alignment in `config.alloy.sample`, standard IF-MIB and system metrics (`up`, `sysUpTime`, `ifOperStatus`, `ifAdminStatus`, `ifHC*Octets`, `ifHC*Pkts`, `if{In,Out}{Errors,Discards}`) match `snmp_exporter` directly, while these extra vendor/computed metrics live under the `snmp_*` prefix.

---

## 5. Other user-facing and data differences

### Counter semantics (`rate()` vs. raw values)
- **`snmp_exporter`** exposes the device's actual SNMP counter value directly as a Prometheus counter/gauge.
- **Ktranslate** emits per-poll **delta gauges** (bytes/packets since the previous 60s poll). `config.alloy.sample` converts those to cumulative values via `otelcol.processor.deltatocumulative` so `rate()` and `increase()` work identically to `snmp_exporter` without adding a `_total` suffix.
- Because `deltatocumulative` accumulates in Alloy memory, **ktranslate counters reset to `0` whenever Alloy restarts**. Always use `rate()` or `increase()` when querying or comparing collectors; never compare raw counter totals.

### Labels
- **Shared after alignment:** `job="integrations/snmp/<device>"`, `job_snmp="integrations/snmp"`, `instance="<device>"`, `snmp_target="<device>"`, and interface labels `ifName`, `ifAlias`, `ifDescr`, `ifIndex`.
- **Ktranslate additions:** `collector="ktranslate"` (lets you distinguish collectors if both run side by side), `snmp_group` (credential/site group), `src_addr`, `deployment_host`, `tags_kentik_model`, and optional inventory labels (`device_role`, `site`, `platform`, `tenant` when populated from NetBox/discovery).

### Enum and state representation
- **`snmp_exporter`** emits numeric enum values by default (with optional `EnumAsInfo` / `EnumAsStateSet` in newer generator configs).
- **Ktranslate** emits numeric values for standard interface state (`ifOperStatus` / `ifAdminStatus`: `1` = up, `2` = down), while some vendor tables carry string state labels alongside numeric values depending on the profile.

### Beyond SNMP polling
- **OOTB `snmp_exporter`** is **SNMP polling only**. If you also want traps, syslog, or flow, you configure separate receivers/exporters.
- **Ktranslate (this repo)** ships a single stack covering **SNMP polling**, **SNMP traps** (Loki), **syslog** (Loki), and **NetFlow / sFlow** (rolled up to `network_io_by_flow_bytes`, aligned to the official Grafana Cloud `ktranslate-netflow` integration).

### Collector health and troubleshooting
- **`snmp_exporter`** health is standard Prometheus scrape telemetry (`up`, `scrape_duration_seconds`, `scrape_samples_scraped`).
- **Ktranslate** exposes per-device `up` plus internal container health metrics (`kentik_ktranslate_chf_*`, visualized in `01 Ktranslate Health`) covering poll queue depth, drops, and OTLP export volume.

---

## Which one should you use?

- **OOTB Grafana Cloud SNMP integration (`snmp_exporter`)** is a good fit if you already have a clean target inventory/SD, want standard Prometheus pull scraping, need full raw MIB coverage (including every interface row or custom compiled MIBs), or want to stay strictly on Grafana's officially supported integration.
- **Ktranslate (this repo)** is a good fit if you want fast subnet/credential discovery across mixed v2c/v3 estates, pre-curated multi-vendor profiles with normalized `snmp_CPU` / `snmp_MemoryUtilization`, lower default interface cardinality, or a single stack that also handles NetFlow/sFlow, traps, and syslog.
- Because `config.alloy.sample` aligns ktranslate's standard MIBs and labels to the `snmp_exporter` contract, you can run both side by side (`collector="ktranslate"` vs. `snmp_exporter`) and share the same dashboards and alerts while migrating.
