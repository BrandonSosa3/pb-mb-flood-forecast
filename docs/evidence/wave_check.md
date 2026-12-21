# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-21 08:03 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
75 forecast snapshots, 74 with results so far, 296,868 matched
point-hours, Fri Nov 13 4 PM – Sun Dec 20 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 148434 | -0.08 | 98.29 | 0.46 | -0.4 |
| NOAA-driven | 148434 | -1.32 | 70.04 | 1.34 | -0.14 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.6 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 37114 | -0.41 | 94.02 | 0.77 | 0.05 |
| NOAA-driven | 37114 | -1.7 | 75.03 | 1.76 | -0.09 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 19536 | 0.04 | 100.95 | 0.4 | -0.4 |
| ECMWF-driven | 12–24 h | 19272 | -0.0 | 99.95 | 0.38 | -0.33 |
| ECMWF-driven | 1–2 days | 37752 | -0.05 | 98.9 | 0.43 | -0.24 |
| ECMWF-driven | 2–4 days | 71874 | -0.14 | 96.78 | 0.51 | -0.5 |
| NOAA-driven | 0–12 h | 19536 | -1.32 | 70.73 | 1.33 | -0.27 |
| NOAA-driven | 12–24 h | 19272 | -1.33 | 70.23 | 1.34 | -0.31 |
| NOAA-driven | 1–2 days | 37752 | -1.31 | 69.84 | 1.32 | -0.14 |
| NOAA-driven | 2–4 days | 71874 | -1.32 | 69.89 | 1.36 | -0.06 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
