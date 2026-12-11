# Data in Grafana

[← back to README](../README.md)

Within a couple minutes of ktranslate polling your devices there should be data in your Grafana Cloud's default Prometheus data source. `config.alloy.sample` aligns ktranslate SNMP metrics **in place** to the Grafana Cloud SNMP integration (`snmp_exporter`) contract:

- **Standard MIB metrics** use unprefixed stock names: `up` (from `PollingStatus`), `sysUpTime` (from `Uptime`), `ifOperStatus`, `ifAdminStatus`, `ifHCInOctets`, `ifHCOutOctets`, `ifHC*Pkts`, `ifInErrors`, `ifOutErrors`, `ifInDiscards`, `ifOutDiscards`. Interface counters are converted from per-poll deltas to cumulative counters via `deltatocumulative`, so PromQL `rate(...)` works identically to `snmp_exporter`.
- **Vendor and ktranslate-specific metrics** drop the `kentik` prefix and use `snmp_*` (`snmp_CPU`, `snmp_MemoryUtilization`, `snmp_tBgpPeerNgConnState`, `snmp_tmnxHwOperState`, etc.).
- **Standard labels**: `job="integrations/snmp/<device>"`, `job_snmp="integrations/snmp"`, `instance="<device>"`, `snmp_target="<device>"`, `snmp_group="<group>"`, `collector="ktranslate"`, and interface labels `ifName`, `ifAlias`, `ifDescr`, `ifIndex`.

> **Changed behavior:** Earlier versions emitted raw `kentik_snmp_*` delta gauges with `device_name` / `if_interface_name` / `tags_snmp_group`. We now align to existing Prometheus / Grafana Cloud SNMP integration patterns so dashboards and alerts work consistently across collectors. See [docs/alloy-relabeling-gotchas.md](alloy-relabeling-gotchas.md) for full details and OTTL/OTLP gotchas.

## Quick verification

This path exports **per-metric** SNMP names over OTLP, aligned in Alloy. There is **no** `kentik_snmp_DeviceMetrics` series here — that name is from legacy AWS `integrations/snmp` dashboards. An empty DeviceMetrics query is not a collector failure.

Open Grafana Cloud → Explore → your default Prometheus data source:

```
count by (snmp_group, snmp_target) (snmp_CPU)
```

or:

```
count by (snmp_group, snmp_target) (up{job_snmp="integrations/snmp"})
```

You should get one row per polled device, grouped by credential group (`snmp_group`). To also see which collector produced the data:

```
count by (snmp_group, snmp_target, collector) (sysUpTime)
```

If the table is empty after a couple minutes, walk [troubleshooting/bring-up.md](../troubleshooting/bring-up.md) (devices YAML → Alloy on `localhost:12346` → this query). Do not `GET` `GC_OTLP_URL` in a browser (404). Confirm `snmpwalk` from the Docker host ([troubleshooting/snmp.md](../troubleshooting/snmp.md)). After changing `groups/*.env`, run `make generate` and restart the affected SNMP poller so `snmp_group` updates on new scrapes.

`GC_OTLP_URL`, `GC_OTLP_ACCOUNT`, and `GC_OTLP_KEY` must come from the **same** OpenTelemetry connection snippet. Mixing stacks/regions looks like “Grafana is empty” while Alloy is healthy locally.

Network gear cardinality — the number of distinct metric time series, which is what Grafana Cloud usage is measured in — is all over the place: a UPS might emit ~50 active series, a large core switch or load balancer might emit 10,000. Plan accordingly.

## Flow data and cardinality

Flow data is high volume, so the `ktranslate_flow` container uses the `--rollups` argument in `compose-base.yaml` to convert raw flow records into a smaller collection of metric series. This is far more cost-effective to store and query than raw flow log lines. The [Sankey panel](https://grafana.com/grafana/plugins/netsage-sankey-panel/) works well to visualize this data after applying the `Group by` transformation to sum bytes.

Two flags govern the cardinality ceiling for the flow metric:

- **`--rollup_interval=60`** — emit one batch of rolled-up series every 60 seconds.
- **`--rollup_top_k=100`** — only emit the top 100 series (by aggregated value) in each batch.

Active-series math: `max ≤ rollup_top_k × (active_series_window / rollup_interval)`. With Grafana Cloud's typical 20-minute active-series window: `100 × (1200 / 60) = 2,000 series` as the worst-case ceiling. In practice traffic patterns are sticky, so steady state is usually a fraction of that.

ktranslate rollups are **gauges** emitted once per `--rollup_interval` (60s), not Prometheus counters. **Do not** `rate(network_io_by_flow_bytes[…])` — it under-reports. Throughput in bits/s is `sum(network_io_by_flow_bytes) * 8 / 60`. Dashboard timeseries use `max_over_time(network_io_by_flow_bytes[$__interval])`.

## Compatibility with the official Grafana Cloud netflow integration

The flow pipeline is aligned with the [official Grafana Cloud ktranslate-netflow integration](https://grafana.com/docs/grafana-cloud/monitor-infrastructure/integrations/integration-reference/integration-ktranslate-netflow/) — `config.alloy.sample` includes an `otelcol.processor.transform "preprocessing"` block (a small Alloy rule that rewrites the data) that renames `kentik.rollup.bytes_by_flow` to `network.io.by_flow` and remaps the flow attributes (`src_addr`, `dst_addr`, `dst_port`, etc. — the labels attached to the data) to OTEL semantic-convention names (the standard OpenTelemetry field names) like `network.local.address` and `network.peer.port`. The flow container's data also gets `service.name=integrations/ktranslate-netflow` so it shows up under that name in Grafana.

What this means in practice:

- You can import the **Netflow overview** dashboard from the official integration page and it will light up against this pipeline.
- The bundled **`02 Network Flow Summary`** dashboard queries the OTEL semconv metric and label names.
- SNMP and discovery containers set their own `OTEL_SERVICE_NAME` (a label identifying which collector produced the data — `ktranslate-snmp-<group>` / `ktranslate-discover-<group>`, plus the `-<host>` suffix when `KTRANS_HOST` is set) so the preprocessing transform's `service.name` rewrite skips them.

## Dashboards, alerts, and skills

**Start here for the dashboard story:** [**docs/dashboards.md**](dashboards.md) — import the full **00–10** set, why **one** Device Details board uses `has_*` hide logic, and the fleet Inventory / Risk / Capacity / Events / Environment / Adjacency boards.

The repo ships a set of assets to get you started:

- **`dashboards/`** — v2 Grafana manifests (source of truth for this repo; import via `python3 scripts/push-dashboards.py`, gcx v2, or Grafana UI — **not** legacy `POST /api/dashboards/db` on tabbed boards):
  - **`00 Ktranslate Architecture`** — deployment guide and links
  - **`01 Ktranslate Health`** — collector CHF / jchf health; filter by `$snmp_group` and `service_name`
  - **`02 Network Flow Summary`** — NetFlow/sFlow rollups (`network_io_by_flow_bytes`; shared flow catalog — no `snmp_group`)
  - **`03 Network Device Summary`** — fleet overview (TabsLayout); `$snmp_group` scopes SNMP panels via `snmp_group=~"$snmp_group"`
  - **`04 Network Device Details`** — per-device drill-down (TabsLayout); `$snmp_group` + `$instance`; conditional `has_*` rows (see [dashboards.md](dashboards.md))
  - **`05 Network Inventory`** — models, SNMP groups, serials, firmware probe
  - **`06 Network Risk`** — hardware / errors / BGP / poller health
  - **`07 Network Capacity`** — CPU, memory, interface util, WAN uplinks
  - **`08 Network Events`** — traps / syslog noise (Loki)
  - **`09 Network Environment`** — thermal, optics/UPS probes
  - **`10 Network Adjacency`** — BGP + portable OSPF/LLDP/HA/wireless

**Push to Grafana Cloud** (from repo root; add to `.env`):

| Variable | Purpose |
|----------|---------|
| `GRAFANA_URL` | `https://<stack>.grafana.net` |
| `GRAFANA_TOKEN` | Service account token with dashboard write (`glsa_…`) |
| `GRAFANA_DASHBOARD_FOLDER` | Optional; default `network-lab` |
| `GRAFANA_DASHBOARD_NAMESPACE` | Optional; default `stacks-<GC_OTLP_ACCOUNT>` |

```bash
python3 scripts/push-dashboards.py
```

Uses the v2 dashboard API. Skips `02 Network Flow Summary.json` by default (`KTRANS_PUSH_SKIP` can override).

**Updating tabbed dashboards:** use gcx or HTTP v2 `GET`/`PUT` — never legacy `POST /api/dashboards/db` on `TabsLayout` boards (flattens tabs). See [configuration.md § snmp_group](configuration.md#snmp_group-on-metrics) for PromQL label naming (`snmp_group` after Alloy renames `tags_snmp_group`).

- **`alerts/`** — example alert rules, a contact point, and a notification template you can adapt.
- **`skills/`** — portable guides for network dashboard design and onboarding new hardware ([`skills/README.md`](../skills/README.md)). Copy into Grafana Cloud Assistant or use as agent context when extending dashboards.
