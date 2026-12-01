# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-01 04:38 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
37 forecast snapshots, 36 with results so far, 139,128 matched
point-hours, Fri Nov 13 4 PM – Mon Nov 30 7 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 69564 | 0.06 | 101.27 | 0.38 | -0.22 |
| NOAA-driven | 69564 | -1.26 | 72.52 | 1.28 | -0.0 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.8 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 17393 | -0.19 | 97.44 | 0.56 | -0.04 |
| NOAA-driven | 17393 | -1.79 | 75.26 | 1.81 | -0.13 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 9504 | 0.11 | 102.29 | 0.35 | -0.25 |
| ECMWF-driven | 12–24 h | 9372 | 0.09 | 101.85 | 0.31 | -0.16 |
| ECMWF-driven | 1–2 days | 17952 | 0.05 | 101.17 | 0.32 | 0.03 |
| ECMWF-driven | 2–4 days | 32736 | 0.04 | 100.84 | 0.44 | -0.37 |
| NOAA-driven | 0–12 h | 9504 | -1.26 | 74.35 | 1.27 | -0.24 |
| NOAA-driven | 12–24 h | 9372 | -1.29 | 72.85 | 1.3 | -0.28 |
| NOAA-driven | 1–2 days | 17952 | -1.25 | 72.4 | 1.26 | -0.08 |
| NOAA-driven | 2–4 days | 32736 | -1.26 | 71.9 | 1.28 | 0.19 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
