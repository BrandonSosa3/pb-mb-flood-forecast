# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-19 18:13 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
72 forecast snapshots, 71 with results so far, 282,612 matched
point-hours, Fri Nov 13 4 PM – Sat Dec 19 7 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 141306 | -0.03 | 99.35 | 0.43 | -0.41 |
| NOAA-driven | 141306 | -1.28 | 70.65 | 1.31 | -0.13 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.5 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 35333 | -0.3 | 95.66 | 0.7 | 0.08 |
| NOAA-driven | 35333 | -1.6 | 76.38 | 1.68 | -0.03 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 18678 | 0.08 | 101.81 | 0.38 | -0.42 |
| ECMWF-driven | 12–24 h | 18414 | 0.04 | 100.85 | 0.36 | -0.34 |
| ECMWF-driven | 1–2 days | 36036 | -0.0 | 99.93 | 0.4 | -0.24 |
| ECMWF-driven | 2–4 days | 68178 | -0.09 | 97.93 | 0.48 | -0.53 |
| NOAA-driven | 0–12 h | 18678 | -1.29 | 71.39 | 1.29 | -0.27 |
| NOAA-driven | 12–24 h | 18414 | -1.28 | 70.93 | 1.3 | -0.31 |
| NOAA-driven | 1–2 days | 36036 | -1.27 | 70.43 | 1.28 | -0.13 |
| NOAA-driven | 2–4 days | 68178 | -1.28 | 70.48 | 1.32 | -0.04 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
