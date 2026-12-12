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

Query: `meter_readings | extend d = ingestion_time() - ts | summarize count(), percentile(d, 50), percentile(d, 95), max(d)`. All 600 events were visible in less than 10 s. Higher rates are below.

## Anomaly (Q2)

Baseline of 12 minutes at 10 events per second (7,200 events, 01:49:52 to 02:01:52 UTC), then `--anomaly 5 3.0 120`: site 5 at three times its load for 120 s from 02:01:53. Query Q2 (`realtime/kql/q2_anomaly.kql`) was run every 15 s from 02:02:02:

| Q2 run (UTC) | Minute flagged | Site 5 load (kW) | Threshold (kW) | z |
|---|---|---|---|---|
| 02:02:02 | 02:01 (7 s of anomaly) | 359 | 328 | 12.0 |
| 02:03:04 | 02:02 (full minute) | 919 | 354 | 54.6 |
| 02:04:06 | 02:03 (anomaly ended 02:03:53) | 901 | 808 | 3.6 |

Only site 5 was flagged in every run. The first alert row appeared 9 s after the injection started; that injection began 7 s before a minute boundary, and Q2 judges only complete minutes, so in general the delay is up to about a minute. The Activator alert mail was not built.

## Higher rates (2026-12-12, 60 s each)

| Rate | Events sent | Delay median | Delay 95th percentile | Delay maximum |
|---|---|---|---|---|
| 25 events/s | 1,500 | about 1.9 s | 3.2 s | 4.2 s |
| 50 events/s | 3,000 | about 1.5 s | 2.3 s | 3.1 s |

All events arrived, with a delay under 10 s. The delays are lower than in the first test at 10 events per second because the Eventstream was already warm. Delays are the worst per-minute figures of the query output.

## Real-Time Dashboard

`rtd_gridpulse` (Fabric Real-Time Dashboard on `eh_gridpulse`) was created from the REST API with four tiles: Q1, Q2, Q3 and events per minute. Screenshot: `screenshots/realtime_dashboard.jpg`. With site 5 at three times its load, the Q1 tile shows site 5 at about 920 kW against 76 to 390 kW for the other sites.

## Limit of Q2 found in this run

The Q2 tile in the screenshot is empty although site 5 was still running at three times its load. Q2 compares the last minute with the mean and standard deviation of the previous hour, and that baseline includes the anomaly itself. After a few minutes of a sustained anomaly (three in this run, whose table held only about 15 minutes of history; a full hour of normal data would last longer), and after several test anomalies within the same hour, the baseline is inflated and the z-score falls below 3 (it was 12.0, then 54.6, then 3.6 in the first test, and nothing after the third test). Q2 is therefore an alert for the start of an abnormal load, not for a long plateau. A baseline that excludes the last 15 minutes would keep flagging a plateau for about 15 minutes. This was not changed, because the Activator alert only needs the start.
