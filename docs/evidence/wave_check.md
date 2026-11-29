# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-11-29 21:41 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
35 forecast snapshots, 34 with results so far, 127,776 matched
point-hours, Fri Nov 13 4 PM – Sun Nov 29 10 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 63888 | 0.06 | 101.17 | 0.39 | -0.21 |
| NOAA-driven | 63888 | -1.31 | 72.31 | 1.33 | 0.05 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.9 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 15973 | -0.22 | 97.0 | 0.57 | -0.05 |
| NOAA-driven | 15973 | -1.81 | 75.38 | 1.83 | -0.16 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 8910 | 0.12 | 102.35 | 0.36 | -0.24 |
| ECMWF-driven | 12–24 h | 8646 | 0.09 | 101.93 | 0.31 | -0.15 |
| ECMWF-driven | 1–2 days | 16500 | 0.05 | 101.1 | 0.33 | 0.06 |
| ECMWF-driven | 2–4 days | 29832 | 0.03 | 100.59 | 0.45 | -0.38 |
| NOAA-driven | 0–12 h | 8910 | -1.29 | 74.32 | 1.31 | -0.22 |
| NOAA-driven | 12–24 h | 8646 | -1.33 | 72.82 | 1.34 | -0.25 |
| NOAA-driven | 1–2 days | 16500 | -1.29 | 72.29 | 1.3 | -0.04 |
| NOAA-driven | 2–4 days | 29832 | -1.32 | 71.53 | 1.34 | 0.26 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
