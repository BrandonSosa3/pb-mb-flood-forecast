# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-17 18:57 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
68 forecast snapshots, 67 with results so far, 263,868 matched
point-hours, Fri Nov 13 4 PM – Thu Dec 17 7 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 131934 | 0.02 | 100.37 | 0.41 | -0.45 |
| NOAA-driven | 131934 | -1.25 | 71.21 | 1.28 | -0.11 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.4 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 32986 | -0.19 | 97.15 | 0.65 | 0.13 |
| NOAA-driven | 32986 | -1.53 | 77.55 | 1.61 | 0.06 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 17622 | 0.12 | 102.76 | 0.37 | -0.45 |
| ECMWF-driven | 12–24 h | 17292 | 0.08 | 101.84 | 0.34 | -0.37 |
| ECMWF-driven | 1–2 days | 33462 | 0.05 | 101.2 | 0.38 | -0.27 |
| ECMWF-driven | 2–4 days | 63558 | -0.05 | 98.83 | 0.47 | -0.57 |
| NOAA-driven | 0–12 h | 17622 | -1.26 | 71.94 | 1.27 | -0.24 |
| NOAA-driven | 12–24 h | 17292 | -1.26 | 71.36 | 1.28 | -0.29 |
| NOAA-driven | 1–2 days | 33462 | -1.24 | 70.94 | 1.26 | -0.1 |
| NOAA-driven | 2–4 days | 63558 | -1.24 | 71.1 | 1.29 | -0.02 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
