# Real-time ingestion and anomaly detection (run of 2026-12-12)

Setup: the simulator (`realtime/simulator.py`) sends JSON readings of the 50 meters to the Eventstream `es_meters` (custom endpoint source, Event Hubs protocol). The Eventstream writes them to the table `meter_readings` of the Eventhouse database `eh_gridpulse` (direct ingestion, JSON mapping `meter_readings_json`). The Eventstream was wired from the Fabric REST API (`updateDefinition`: one custom endpoint source, the default stream, one Eventhouse destination). The connection string was read from the source's connection endpoint of the Eventstream API, not from Key Vault, and is not stored in the repository.

## Ingestion delay (criterion 3, "visible within 10 s")

Test of 60 seconds at 10 events per second, 2026-12-12 01:47:44 to 01:48:46 UTC:

| Measure | Result |
|---|---|
| Events sent / rows in `meter_readings` | 600 / 600 |
| Delay `ingestion_time() - ts`, median | 3.9 s |
| Delay, 95th percentile | 6.5 s |
| Delay, maximum | 8.0 s |

Query: `meter_readings | extend d = ingestion_time() - ts | summarize count(), percentile(d, 50), percentile(d, 95), max(d)`. All 600 events were visible in less than 10 s. Only the rate of 10 events per second was tested; 25 and 50 events per second were not.

## Anomaly (Q2)

Baseline of 12 minutes at 10 events per second (7,200 events, 01:49:52 to 02:01:52 UTC), then `--anomaly 5 3.0 120`: site 5 at three times its load for 120 s from 02:01:53. Query Q2 (`realtime/kql/q2_anomaly.kql`) was run every 15 s from 02:02:02:

| Q2 run (UTC) | Minute flagged | Site 5 load (kW) | Threshold (kW) | z |
|---|---|---|---|---|
| 02:02:02 | 02:01 (7 s of anomaly) | 359 | 328 | 12.0 |
| 02:03:04 | 02:02 (full minute) | 919 | 354 | 54.6 |
| 02:04:06 | 02:03 (anomaly ended 02:03:53) | 901 | 808 | 3.6 |

Only site 5 was flagged in every run. The first alert row appeared 9 s after the injection started. The Activator alert mail and the Real-Time Dashboard were not built in this run.
