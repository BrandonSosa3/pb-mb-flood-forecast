# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-11-30 10:49 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
36 forecast snapshots, 35 with results so far, 133,056 matched
point-hours, Fri Nov 13 4 PM – Mon Nov 30 1 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 66528 | 0.06 | 101.37 | 0.39 | -0.23 |
| NOAA-driven | 66528 | -1.28 | 72.44 | 1.3 | 0.01 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.8 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 16634 | -0.2 | 97.25 | 0.57 | -0.03 |
| NOAA-driven | 16634 | -1.8 | 75.31 | 1.82 | -0.12 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 9240 | 0.12 | 102.46 | 0.36 | -0.26 |
| ECMWF-driven | 12–24 h | 8976 | 0.1 | 102.08 | 0.31 | -0.16 |
| ECMWF-driven | 1–2 days | 17160 | 0.06 | 101.31 | 0.33 | 0.04 |
| ECMWF-driven | 2–4 days | 31152 | 0.04 | 100.84 | 0.45 | -0.38 |
| NOAA-driven | 0–12 h | 9240 | -1.27 | 74.38 | 1.28 | -0.24 |
| NOAA-driven | 12–24 h | 8976 | -1.3 | 72.89 | 1.31 | -0.27 |
| NOAA-driven | 1–2 days | 17160 | -1.26 | 72.42 | 1.27 | -0.07 |
| NOAA-driven | 2–4 days | 31152 | -1.29 | 71.68 | 1.31 | 0.21 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
