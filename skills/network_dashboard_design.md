# Network Dashboards — Design Patterns

Reference for visual and structural consistency in a **ktranslate-based Network Device Details** dashboard (ktranslate polling, aligned in Alloy to the snmp_exporter naming contract). Apply when adding panels, rows, or tabs on **any Grafana Cloud stack** running ktranslate.

**Companion skill:** [Expanding for New Hardware](network_dashboard_new_hardware.md)

**Portability:** Assumes ktranslate behind the Alloy alignment in `config.alloy.sample` (SNMP as stock names like `ifHCInOctets` and `snmp_*`, ping as `kentik_ping_*`, flows as `network_io_by_flow_bytes`). Does not assume specific hostnames, panel IDs, dashboard UIDs, or vendor MIBs unless labeled as examples.

---

## Conventions used in this document

| Symbol | Meaning |
|--------|---------|
| `$device` | Your dashboard's **single-device** template variable (PromQL label `snmp_target` on SNMP series; `device_name` on ping, flow and CHF series, which Alloy does not rename) |
| `$interface` | Interface selector variable (PromQL label `ifName`) |
| `$datasource` | Prometheus datasource variable — never hardcode datasource UIDs |

Replace `$device` with whatever your import uses (`$instance` on Device Details, `$snmp_target` on the fleet boards).

---

## ktranslate data model (PromQL)

Alloy converts ktranslate's per-poll deltas into cumulative counters (`deltatocumulative`) and drops the `_total` suffix, so interface counters behave like `snmp_exporter` and `rate()` is correct. Flow rollups and `kentik_ping_*` are still gauges.

| Metric family | Recommended | Avoid |
|---------------|-------------|-------|
| Interface octets (bps) | `rate(ifHCInOctets{snmp_target=~"$device"}[$__rate_interval]) * 8` | `kentik_snmp_ifHCInOctets * 8 / 60` (old delta-gauge math), `rate()` over a series that is already a gauge |
| Interface errors/s | `rate(ifInErrors{...}[$__rate_interval])` | raw `ifInErrors` divided by anything (it is cumulative now) |
| Interface error % | `100 * rate(ifInErrors{...}[$__rate_interval]) / (rate(ifHCInUcastPkts{...}[$__rate_interval]) + 1)` | mixing a raw counter with a rate |
| Memory % | `snmp_MemoryUtilization` when exported | Manual `Used / (Used + Available)` |
| CPU % | `snmp_CPU` | `kentik_snmp_CPU` |
| Poll health | `snmp_PollingHealth`, `up{job_snmp="integrations/snmp"}` | `kentik_snmp_PollingHealth` |
| Flow bytes | `max_over_time(network_io_by_flow_bytes[...])` (60s rollup gauges; bps is `* 8 / 60`) | `rate(network_io_by_flow_bytes[...])` |
| Ping | `kentik_ping_AvgRttMs{device_name=~"$device"}` | `snmp_target` on ping series (it is not set) |

Standard MIB metrics keep stock names (`ifHC*Octets`, `ifHC*Pkts`, `if*Errors`, `if*Discards`, `ifOperStatus`, `ifAdminStatus`, `sysUpTime`, `up`). Everything else vendor or computed is `snmp_<Name>`. Hyphenated names (for example `snmp_digital-sen1-1`) need `{__name__="..."}` selectors.

**Fleet vs drill-down filters:**

- **Device Details** (single device): `snmp_target=~"$device"` only.
- **Device Summary** (fleet): `snmp_group=~"$snmp_group"` plus `snmp_target=~"$snmp_target"`. Do not group by `provider`, `tags_snmp_group` or `if_interface_name`; those labels are gone from SNMP series.

**Stale series:** after collector moves or IP changes, old series may linger. Use `max by (snmp_target)(...)` on drill-down scalars to collapse duplicates. A long `last_over_time` window or `topk(1)` / `bottomk(1)` will pick up series from earlier lab incarnations (old host, old IPs) with wrong labels and uptime; prefer a short window (15m) and sanity check against a plain instant query.

---

## Layout structure

- **Root:** `TabsLayout`
- **Typical tabs:** Overview, Interfaces, Hardware Sensors, Connections, Telemetry (your import may differ)
- **Within each tab:** `RowsLayout` → `GridLayout` rows
- **Grid width:** 24 columns

---

## Naming conventions

### Row vs panel titles

- **Row header** = section topic (e.g. "CPU Utilization", "Memory")
- **Stat** = current value — may share the row name
- **Timeseries** = distinct title — append **" Over Time"** or describe breakdown
- **Table** = descriptive suffix — "Peer Status", "Sensor Data", not the same as the row title

---

## Conditional rows (`has_*` variables)

Hidden QueryVariables gate rows. Non-empty → show row; empty → hide row.

```
kind: QueryVariable
name: has_<feature>
hide: hideVariable
refresh: onTimeRangeChanged
query:
  group: prometheus
  qryType: 1   # LabelValues
  label: snmp_target
  metric: <gate metric — must exist when row should show>
  labelFilters: [{ snmp_target =~ "$device" }]   # ping gates use device_name
```

**Row visibility:**

```
visibility: show
condition: and
items: [{ kind: ConditionalRenderingVariable, variable: "has_<feature>", operator: "matches", value: ".+" }]
```

### Metric-family rules

| Gate | Gate metric family |
|------|-------------------|
| `has_ping` | **`kentik_ping_*`** — e.g. `kentik_ping_PacketLossPct`, filtered and labeled with `device_name` (ping series have no `snmp_target`) |
| Most SNMP rows | `snmp_*` or stock-named series matching what panels query, filtered with `snmp_target` |

### Dead gate metrics (common import bug)

The gate `metric` must be a series that **actually exists** for the device **and** matches what panels query. Examples seen in the wild:

| Symptom | Typical cause | Fix |
|---------|---------------|-----|
| Memory row hidden on modern profiles | Gate uses `hrStorageUsedPercent`, panels use `MemoryUtilization` | Point gate at `MemoryUtilization` |
| Ping row always hidden | Gate uses an SNMP metric, or filters ping with `snmp_target` | Use `kentik_ping_PacketLossPct{device_name=~"$device"}` |
| Row visible but empty | Gate OK, panel query wrong | Align panel PromQL |

Verify with Explore: `count(<gate_metric>{snmp_target="<device>"})` (`device_name` for ping).

---

## Dashboard variable stack (typical)

```
$datasource  →  $device  →  $interface (multi, includeAll)
```

- All queries use `$datasource` — no hardcoded UID.
- Base filter: `snmp_target=~"$device"` (and `snmp_group=~"$snmp_group"` on fleet boards).
- Interface panels: `ifName=~"$interface"` — do not hardcode `".*"`.
- **Variables can be tab-scoped** (`TabsLayoutTab.spec.variables`, for example `interface_name` on the Interfaces tab), not only in `spec.variables`. When checking that a `$name` is defined, walk both.

---

## Timeseries panel config

**Width threshold: 17 columns** (~70% of 24-col grid).

### Wide (≥ 17 cols)

```
lineWidth: 2
tooltip: { mode: multi }
legend: { displayMode: table, placement: right, calcs: [min, mean, max] }
```

### Compact (< 17 cols)

In/Out pairs (12+12):

```
lineWidth: 1
tooltip: { mode: single }
legend: { calcs: [] }
```

Shared defaults: `palette-classic`, `min: 0`, `fillOpacity: 10`, `spanNulls: 600000`, `stacking.mode: none`.

### Flow tab exception

Stacked **area** for NetFlow/sFlow — intentional deviation:

```
lineWidth: 0
fillOpacity: 80
spanNulls: false
legend: { calcs: [max] }
```

Do not normalize flow panels to standard line style.

---

## Panel pair (stat + timeseries)

| Width | Type | Role |
|-------|------|------|
| 7 | stat | Current KPI |
| 17 | timeseries | Trend |

---

## In/Out split (interface metrics)

Two panels — never combined:

```
Left:  x:0,  width:12 — title suffix " In"
Right: x:12, width:12 — title suffix " Out"
```

Traffic, utilization, errors, drops, error %, unicast/broadcast/multicast, queue drops.

---

## Table panels

- **Width:** 24 cols default
- **Query:** `instant: true`, `range: false`
- **No** `format: table` on Prometheus targets — use transformations
- **One query per panel** unless using SQL Expression to JOIN frames

### Column cleanup (`organize`)

Always hide collector/metadata labels, including **`deployment_host`** (ktranslate host — not the network device):

`Time`, `Index`, `__name__`, `deployment_host`, `job`, `job_snmp`, `instance`, `collector`, `instrumentation_name`, `eventType`, `entity_serial`, `entity_model`, `mib_name`, `mib_table`, `objectIdentifier`, `service_name`, `service_instance_id`, `src_addr`, `tags_container_service`, `tags_kentik_model`, `snmp_group` (unless the table shows it as a column)

Table rename and index keys must use the **current** label names (`ifName`, `ifAlias`, `ifDescr`, `snmp_group`). A rename keyed on `if_interface_name` or `tags_snmp_group` silently does nothing and the table shows the raw label as the header.

Prefer **string state labels** on series when ktranslate emits them alongside numeric values.

---

## Series-to-table: `labelsToFields → merge → organize`

Required for multi-series state tables (BGP, OSPF, fans, PSU, NTP, stack members, etc.).

1. **labelsToFields** — labels become columns
2. **merge** — **required**; without it only the first series row appears
3. **organize** — exclude noise + rename; exclude leftover numeric metric column

**Symptoms:**

| Symptom | Missing step |
|---------|----------------|
| Only 1 row | `merge` |
| `metric{label=...}` header | `labelsToFields` |
| Wrong colors on state | override targets string column, not numeric `Value` |

---

## Dynamic state-as-label metrics

ktranslate may encode state as numeric value **and** string label. State transitions create **new series**; stale series linger ~5 min → duplicate instant-table rows.

**Dedup:** `topk by (snmp_target, <entity_key>) (1, <metric>{snmp_target=~"$device"})` — prefer higher ordinal FSM values when applicable (confirm enum per vendor MIB).

Do not rely on timestamp-based dedup alone — stale and new series often share scrape time.

---

## Table column naming

- `entity_name` → `Component`; `ifName` → `Interface`
- `*OperStatus`/`*OperState` → `Oper Status`
- State enums → `State`
- Units in headers: `Temp (°C)`, `Speed (RPM)`, `RTT (ms)`

After `labelsToFields`, exclude the numeric metric column (e.g. `snmp_tBgpPeerNgConnState`).

---

## Status column colors

1. Value mappings with semantic colors
2. `custom.cellOptions: { type: "color-background" }`

Multi-query SQL tables: use **`byFrameRefID`** overrides — not `defaults.mappings`.

---

## SQL expression panels (join several queries)

Server-side SQL expressions (`__expr__`, `type: sql`) take the Prometheus queries as tables `A`, `B`, ... with the value in `__value__`. A query that returns no series gives a table with **no columns**, so any SQL that names one of its columns fails with `table "a" does not have column "x"` and the panel shows a red error. Empty is a normal state; the panel should show an empty table, not an error.

1. **Guarantee the columns exist.** End each input with a placeholder row carrying every label the SQL references: `(<expr>) or on() label_replace(label_replace(vector(0), "ifName", "__no_data__", "", ""), "ifAlias", "__no_data__", "", "")`. `or on()` adds the row only when the input is completely empty. Filter it out in SQL with `WHERE A.ifName != '__no_data__'`.
2. **Join from the always-populated side.** Use `LEFT JOIN` from the driving table and `COALESCE` the rest. A plain `JOIN` returns nothing when one side is empty and silently drops rows when one side has fewer entries.
3. **Only reference labels the series really have.** `sum by (...)` and `max by (...)` emit only the labels you list; a renamed label (`if_interface_name` to `ifName`) is a missing SQL column.
4. **Test the empty cases.** Run the chain once as normal, then once per input with that input emptied (point it at a nonexistent device) and confirm no error. `local/scripts/audit-dashboard-sql.py` in network-o11y-demo does this for every SQL panel on a stack.
5. **Do not hard-code absent optional data.** If a field is not exported (interface IPs, build version), drop the column or show an explicit "not collected" and say so in the panel description.

---

## PromQL quick reference

```promql
# Device-level scalars
max by (snmp_target) (snmp_CPU{snmp_target=~"$device"})

# Interface-level
sum by (ifName) (rate(ifHCInOctets{snmp_target=~"$device", ifName=~"$interface"}[$__rate_interval])) * 8

# Ping (separate metric family, not renamed by Alloy)
avg by (device_name) (kentik_ping_AvgRttMs{device_name=~"$device"})
```

- **Stats/tables:** instant queries
- **Timeseries:** range queries (`instant: false`)

---

## See also

- [Expanding for New Hardware](network_dashboard_new_hardware.md)
- [Skills README](README.md) — prerequisites and variable mapping
