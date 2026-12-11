# Grafana Network Dashboard skills (portable)

Two companion guides for **ktranslate-based Network Device Details** dashboards on **any Grafana Cloud stack**. Use them as Grafana Cloud Assistant skills, operator runbooks, or agent context when importing or extending the ktranslate dashboard set.

| Skill | File | Use when |
|-------|------|----------|
| **Design Patterns** | [Design Patterns](network_dashboard_design.md) | Adding/editing panels, rows, tabs, tables, naming, layout |
| **Expanding for New Hardware** | [Expanding for New Hardware](network_dashboard_new_hardware.md) | Onboarding a new vendor, SNMP profile, or device type |

## Prerequisites (any stack)

- **Collector:** [ktranslate](https://github.com/kentik/ktranslate) exporting OTLP metrics to Grafana Cloud Prometheus
- **Alloy alignment:** `config.alloy.sample` renames ktranslate SNMP series to the snmp_exporter contract. Standard MIB metrics keep stock names (`ifHCInOctets`, `ifOperStatus`, `sysUpTime`, `up`), vendor and computed metrics are `snmp_*` (`snmp_CPU`, `snmp_PollingHealth`). Ping stays `kentik_ping_*`, flows are `network_io_by_flow*`.
- **Dashboard:** Network Device Details style board — **TabsLayout** v2 manifest (not legacy `POST /api/dashboards/db` flattening)
- **Device identity label:** `snmp_target` on SNMP series; `device_name` on ping, flow and CHF series (dashboard variable name may differ — see below)

**Why one Details board + `has_*`:** see [docs/dashboards.md](../docs/dashboards.md) — import the full 00–04 set; conditional rows keep vendor-specific panels hidden until the selected device exports the gate metric.

## Variable mapping (after import)

Imported dashboards may name the device selector differently. **Do not hardcode hostnames** in queries.

| Role | Label in PromQL | Common variable names |
|------|-----------------|-------------------------|
| Single device (Device Details) | `snmp_target` | `$instance`, `$device` |
| Fleet filter (Device Summary) | `snmp_target` + `snmp_group` | `$snmp_target`, `$snmp_group` |
| Interface drill-down | `ifName` | `$interface_name`, `$interface` |
| Flow board device | `device_name` | `$device_name` |

In these skills, **`$device`** means *your* single-device selector variable. Replace with the name shown in **Dashboard settings → Variables**.

## What is stack-specific vs portable

| Portable (all ktranslate + Grafana Cloud) | Adapt per deployment |
|-------------------------------------------|----------------------|
| TabsLayout / row / grid layout | Dashboard UID, folder, datasource variable |
| `has_*` conditional rows | Exact list of `has_*` vars on your import |
| `labelsToFields → merge → organize` for tables | Column renames per vendor MIB |
| Hide `deployment_host`, `src_addr`, SNMP junk labels | Extra labels your stack adds |
| `kentik_ping_*` (`device_name`) vs `snmp_*` (`snmp_target`) gate metrics | Gate metric per vendor (see expand skill) |
| `rate(ifHC*Octets[$__rate_interval]) * 8` for bps | Whether your Alloy applies the same alignment |
| `max by(snmp_target)` to collapse stale series | Whether you multi-home collectors |
| SQL expression inputs with `or on()` placeholder rows | Which labels your SQL references |

| Not portable — verify on your fleet |
|---------------------------------------|
| BGP/OSPF/HSRP enum numeric mappings (vendor MIB) |
| `has_memory` gate metric (`hrStorageUsedPercent` vs `MemoryUtilization`) |
| Nokia SRL metric names (`tBgpPeerNgConnState`, `tmnxHwOperState`, …) |

## ktranslate PromQL (all stacks)

ktranslate sends per-poll deltas. Alloy (`deltatocumulative`, then `convert_sum_to_gauge`) turns SNMP interface and error series into cumulative counters without `_total`, so they work with `rate()` exactly like `snmp_exporter`:

| Use | Avoid |
|-----|-------|
| `rate(ifHCInOctets{...}[$__rate_interval]) * 8` for bps | `kentik_snmp_ifHCInOctets * 8 / 60` (old delta math) |
| `rate(ifInErrors{...}[$__rate_interval])` for errors/s | raw `ifInErrors` divided by a rate |
| `snmp_MemoryUtilization` when profile tags support it | Hand-rolled Used/Available ratios |
| `max_over_time(network_io_by_flow_bytes[...])` for flow rollups | `rate(network_io_by_flow_bytes[...])` (rollups are 60s gauges) |

See [docs/grafana.md](../docs/grafana.md) and [docs/alloy-relabeling-gotchas.md](../docs/alloy-relabeling-gotchas.md) for the full contract and OTTL traps.

## Importing into Grafana Cloud Assistant

1. Copy the markdown body of each skill file (below the title) into a new **Assistant skill** on your stack.
2. Name them: `Network Dashboard — Design Patterns` and `Network Dashboard — Expanding for New Hardware`.
3. Cross-reference: the expand skill should point assistants at the design patterns skill.
4. After UI edits to dashboards, re-export manifests (gcx v2 or HTTP GET) — do not rely on stale JSON.

## Safe dashboard edits (v2 TabsLayout)

- **GET** full manifest → edit `spec.elements` / layout → **PUT** with `resourceVersion`
- **Do not** `POST /api/dashboards/db` on tabbed v2 boards (flattens tabs)

See also: [docs/grafana.md](../docs/grafana.md) in this repo for UID migration and fleet dashboard notes.

## network-o11y-demo lab (optional)

This repo's local lab uses the same skills with extra helpers under `local/`:

- Live dashboard pulls: `make -C local dash-live-sync`
- SNMP profiles: `local/snmp-profiles/`
- Operator PromQL notes: `local/docs/dashboard-query-lessons.md`

Those paths are **not** required on other stacks.
