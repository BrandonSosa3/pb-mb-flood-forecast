# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-01 18:18 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
38 forecast snapshots, 37 with results so far, 143,088 matched
point-hours, Fri Nov 13 4 PM – Tue Dec 01 7 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 71544 | 0.07 | 101.56 | 0.38 | -0.22 |
| NOAA-driven | 71544 | -1.24 | 72.72 | 1.26 | -0.01 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.7 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 17895 | -0.18 | 97.54 | 0.56 | -0.02 |
| NOAA-driven | 17895 | -1.78 | 75.2 | 1.8 | -0.12 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 9768 | 0.12 | 102.45 | 0.36 | -0.25 |
| ECMWF-driven | 12–24 h | 9504 | 0.09 | 101.93 | 0.31 | -0.17 |
| ECMWF-driven | 1–2 days | 18480 | 0.06 | 101.4 | 0.33 | 0.02 |
| ECMWF-driven | 2–4 days | 33792 | 0.06 | 101.25 | 0.44 | -0.37 |
| NOAA-driven | 0–12 h | 9768 | -1.23 | 74.67 | 1.25 | -0.25 |
| NOAA-driven | 12–24 h | 9504 | -1.28 | 72.89 | 1.29 | -0.28 |
| NOAA-driven | 1–2 days | 18480 | -1.23 | 72.61 | 1.24 | -0.09 |
| NOAA-driven | 2–4 days | 33792 | -1.25 | 72.12 | 1.26 | 0.17 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
