# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-24 08:02 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
81 forecast snapshots, 80 with results so far, 322,080 matched
point-hours, Fri Nov 13 4 PM – Wed Dec 23 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 161040 | -0.05 | 98.96 | 0.47 | -0.37 |
| NOAA-driven | 161040 | -1.3 | 70.93 | 1.33 | -0.12 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.6 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 40260 | -0.3 | 95.68 | 0.76 | 0.1 |
| NOAA-driven | 40260 | -1.61 | 76.88 | 1.69 | -0.0 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 21120 | 0.07 | 101.55 | 0.41 | -0.36 |
| ECMWF-driven | 12–24 h | 20856 | 0.03 | 100.72 | 0.4 | -0.29 |
| ECMWF-driven | 1–2 days | 40920 | -0.03 | 99.33 | 0.43 | -0.21 |
| ECMWF-driven | 2–4 days | 78144 | -0.11 | 97.58 | 0.52 | -0.48 |
| NOAA-driven | 0–12 h | 21120 | -1.32 | 71.27 | 1.33 | -0.23 |
| NOAA-driven | 12–24 h | 20856 | -1.32 | 70.85 | 1.33 | -0.29 |
| NOAA-driven | 1–2 days | 40920 | -1.29 | 70.72 | 1.31 | -0.12 |
| NOAA-driven | 2–4 days | 78144 | -1.3 | 70.96 | 1.35 | -0.05 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
