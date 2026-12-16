# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-16 12:59 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
65 forecast snapshots, 64 with results so far, 252,780 matched
point-hours, Fri Nov 13 4 PM – Wed Dec 16 1 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 126390 | 0.01 | 100.32 | 0.43 | -0.46 |
| NOAA-driven | 126390 | -1.27 | 71.18 | 1.3 | -0.1 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.5 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 31603 | -0.21 | 96.98 | 0.65 | 0.14 |
| NOAA-driven | 31603 | -1.53 | 77.66 | 1.62 | 0.04 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 16698 | 0.12 | 102.71 | 0.38 | -0.46 |
| ECMWF-driven | 12–24 h | 16434 | 0.08 | 101.83 | 0.35 | -0.38 |
| ECMWF-driven | 1–2 days | 32076 | 0.05 | 101.17 | 0.39 | -0.28 |
| ECMWF-driven | 2–4 days | 61182 | -0.05 | 98.77 | 0.48 | -0.58 |
| NOAA-driven | 0–12 h | 16698 | -1.29 | 71.84 | 1.3 | -0.24 |
| NOAA-driven | 12–24 h | 16434 | -1.29 | 71.34 | 1.31 | -0.28 |
| NOAA-driven | 1–2 days | 32076 | -1.27 | 70.94 | 1.28 | -0.09 |
| NOAA-driven | 2–4 days | 61182 | -1.27 | 71.07 | 1.31 | -0.01 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
