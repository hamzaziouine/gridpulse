# Fabric runs and live forecast accuracy

Read on 2026-12-11 from the workspace `ws_gridpulse` (Monitor hub, lakehouse, MLflow items, SQL analytics endpoint). Screenshots are in `screenshots/`.

## Pipeline runs

| Pipeline | Runs | Succeeded | Failed |
|---|---|---|---|
| `pl_backfill`, 2026-11-23 | 1 | 1 | 0 |
| `pl_daily_ingest`, by hand, 2026-11-23 | 2 | 2 | 0 |
| `pl_daily_ingest`, scheduled, 2026-11-24 to 2026-12-10 | 17 | 15 | 2 |

In both failed runs the copies, `nb_bronze`, `nb_silver` and `nb_gold` succeeded. `nb_predict` failed and `fail_pipeline` marked the run Failed. No alert was sent, because `mail_failure` is not deployed.

| Run date | Run ID | Error |
|---|---|---|
| 2026-12-06 | `d27431b7` | 2451, `RuntimeError: demand known only up to 2026-12-04; need 2026-12-05` (the notebook's guard: the demand for 2026-12-05 was not in the data yet) |
| 2026-12-09 | `573f167e` | 2011, `Request user auth token failed ... Unable to connect to the remote server ... 51.116.147.34:443` (network error inside the platform) |

Because of these two runs there is no live forecast for 2026-12-07 and 2026-12-10. At the time of both failures the `nb_predict` activity had `retry: 0`. On 2026-12-11 the deployed `pl_daily_ingest` and `infra/fabric/gen_pipelines.py` were set to 2 retries, 120 s apart, for `nb_predict`. A retry can recover a passing error such as the one of 2026-12-09. It would not have recovered 2026-12-06, because `nb_predict` does not copy the IESO data again. The first scheduled run with this setting, on 2026-12-11 (run `97a8f711`, 13:15 to 13:43 UTC), succeeded.

## Live forecast accuracy

```sql
SELECT COUNT(*) AS live_hours, COUNT(actual_mw) AS hours_with_actual,
       MIN(est_date) AS first_day, MAX(est_date) AS last_day,
       ROUND(AVG(ABS(forecast_mw - actual_mw) / actual_mw) * 100, 2) AS live_mape_pct,
       ROUND(AVG(ABS(naive168_mw - actual_mw) / actual_mw) * 100, 2) AS naive_mape_pct,
       ROUND(AVG(ABS(forecast_mw - actual_mw)), 0) AS live_mae_mw
FROM dbo.gold_forecast
WHERE split = 'live';
```

| live_hours | hours_with_actual | first_day | last_day | live_mape_pct | naive_mape_pct | live_mae_mw |
|---|---|---|---|---|---|---|
| 384 | 360 | 2026-11-24 | 2026-12-11 | 2.65 | 5.22 | 448 |

The 360 hours are 15 target days between 2026-11-24 and 2026-12-09. This is a short, single-season window.

## Highest demand hour

`SELECT TOP 3 * FROM dbo.gold_top_peaks ORDER BY peak_rank;` ranks first 2026-07-14, hour ending 17 EST (21:00 UTC), 25,646 MW at 36.4 °C, the same as the local run.

## Screenshots

| File | Shows |
|---|---|
| `fabric_pipeline_runs_nov.png`, `fabric_pipeline_runs_dec.png` | Monitor hub, daily pipeline runs |
| `fabric_backfill_run.png` | Monitor hub, the backfill run |
| `lakehouse_gold_tables.png` | Lakehouse explorer, gold tables |
| `nb_gold_row_counts.png` | `nb_gold` snapshot of the 2026-12-10 run, row counts |
| `forecast_eval_holdout.png` | `gold_forecast_eval`, monthly errors |
| `mlflow_experiment_run.png`, `mlflow_run_metrics.png` | Experiment `exp_gridpulse_forecast`, training run |
| `mlflow_model_version.png` | Registered model `gridpulse_lgbm`, version 1 |
| `live_mape_query.png` | Result of the live accuracy query |
