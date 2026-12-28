# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-28 09:00 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
89 forecast snapshots, 88 with results so far, 355,476 matched
point-hours, Fri Nov 13 4 PM – Sun Dec 27 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 177738 | -0.03 | 99.33 | 0.44 | -0.3 |
| NOAA-driven | 177738 | -1.23 | 71.71 | 1.27 | -0.16 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.5 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 44437 | -0.29 | 95.77 | 0.74 | 0.08 |
| NOAA-driven | 44437 | -1.6 | 76.66 | 1.67 | -0.01 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 23232 | 0.07 | 101.61 | 0.39 | -0.28 |
| ECMWF-driven | 12–24 h | 22968 | 0.04 | 100.9 | 0.38 | -0.22 |
| ECMWF-driven | 1–2 days | 45144 | -0.02 | 99.61 | 0.41 | -0.17 |
| ECMWF-driven | 2–4 days | 86394 | -0.08 | 98.13 | 0.49 | -0.39 |
| NOAA-driven | 0–12 h | 23232 | -1.26 | 71.79 | 1.27 | -0.26 |
| NOAA-driven | 12–24 h | 22968 | -1.25 | 71.49 | 1.28 | -0.32 |
| NOAA-driven | 1–2 days | 45144 | -1.23 | 71.51 | 1.25 | -0.17 |
| NOAA-driven | 2–4 days | 86394 | -1.23 | 71.86 | 1.28 | -0.1 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
