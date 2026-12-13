# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-13 05:36 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
58 forecast snapshots, 57 with results so far, 228,096 matched
point-hours, Fri Nov 13 4 PM – Sat Dec 12 7 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 114048 | -0.0 | 99.96 | 0.44 | -0.35 |
| NOAA-driven | 114048 | -1.31 | 71.7 | 1.34 | -0.19 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.7 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 28513 | -0.23 | 96.68 | 0.68 | 0.17 |
| NOAA-driven | 28513 | -1.56 | 77.66 | 1.64 | 0.07 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 15048 | 0.12 | 102.45 | 0.38 | -0.36 |
| ECMWF-driven | 12–24 h | 14718 | 0.06 | 101.33 | 0.35 | -0.26 |
| ECMWF-driven | 1–2 days | 28776 | 0.03 | 100.68 | 0.4 | -0.13 |
| ECMWF-driven | 2–4 days | 55506 | -0.07 | 98.51 | 0.5 | -0.5 |
| NOAA-driven | 0–12 h | 15048 | -1.32 | 72.56 | 1.34 | -0.34 |
| NOAA-driven | 12–24 h | 14718 | -1.33 | 71.98 | 1.35 | -0.39 |
| NOAA-driven | 1–2 days | 28776 | -1.3 | 71.51 | 1.32 | -0.19 |
| NOAA-driven | 2–4 days | 55506 | -1.3 | 71.48 | 1.36 | -0.09 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
