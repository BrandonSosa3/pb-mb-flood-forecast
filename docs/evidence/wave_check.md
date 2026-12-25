# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-25 08:20 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
83 forecast snapshots, 82 with results so far, 330,000 matched
point-hours, Fri Nov 13 4 PM – Thu Dec 24 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 165000 | -0.04 | 99.01 | 0.46 | -0.35 |
| NOAA-driven | 165000 | -1.29 | 70.8 | 1.32 | -0.11 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.6 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 41253 | -0.3 | 95.69 | 0.76 | 0.1 |
| NOAA-driven | 41253 | -1.61 | 76.83 | 1.68 | -0.0 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 21648 | 0.07 | 101.62 | 0.41 | -0.32 |
| ECMWF-driven | 12–24 h | 21384 | 0.04 | 100.79 | 0.39 | -0.26 |
| ECMWF-driven | 1–2 days | 41976 | -0.03 | 99.37 | 0.42 | -0.21 |
| ECMWF-driven | 2–4 days | 79992 | -0.11 | 97.62 | 0.51 | -0.47 |
| NOAA-driven | 0–12 h | 21648 | -1.31 | 71.13 | 1.32 | -0.21 |
| NOAA-driven | 12–24 h | 21384 | -1.3 | 70.72 | 1.32 | -0.27 |
| NOAA-driven | 1–2 days | 41976 | -1.28 | 70.59 | 1.3 | -0.11 |
| NOAA-driven | 2–4 days | 79992 | -1.29 | 70.85 | 1.34 | -0.04 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
