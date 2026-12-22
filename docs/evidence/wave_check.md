# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-22 08:11 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
77 forecast snapshots, 76 with results so far, 305,184 matched
point-hours, Fri Nov 13 4 PM – Mon Dec 21 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 152592 | -0.06 | 98.55 | 0.47 | -0.4 |
| NOAA-driven | 152592 | -1.3 | 70.77 | 1.34 | -0.17 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.6 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 38167 | -0.35 | 94.93 | 0.78 | 0.06 |
| NOAA-driven | 38167 | -1.63 | 76.43 | 1.71 | -0.09 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 19998 | 0.04 | 100.98 | 0.41 | -0.38 |
| ECMWF-driven | 12–24 h | 19800 | 0.0 | 100.1 | 0.39 | -0.32 |
| ECMWF-driven | 1–2 days | 38808 | -0.05 | 98.95 | 0.44 | -0.23 |
| ECMWF-driven | 2–4 days | 73986 | -0.12 | 97.25 | 0.53 | -0.51 |
| NOAA-driven | 0–12 h | 19998 | -1.32 | 71.1 | 1.33 | -0.28 |
| NOAA-driven | 12–24 h | 19800 | -1.32 | 70.74 | 1.34 | -0.33 |
| NOAA-driven | 1–2 days | 38808 | -1.3 | 70.45 | 1.31 | -0.17 |
| NOAA-driven | 2–4 days | 73986 | -1.29 | 70.86 | 1.35 | -0.09 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
