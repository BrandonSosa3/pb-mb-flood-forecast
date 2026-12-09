# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-09 13:54 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
52 forecast snapshots, 51 with results so far, 203,808 matched
point-hours, Fri Nov 13 4 PM – Wed Dec 09 4 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 101904 | -0.02 | 99.57 | 0.44 | -0.26 |
| NOAA-driven | 101904 | -1.29 | 72.44 | 1.33 | -0.09 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.9 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 25479 | -0.26 | 96.4 | 0.7 | 0.18 |
| NOAA-driven | 25479 | -1.6 | 77.64 | 1.66 | 0.05 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 13464 | 0.1 | 102.04 | 0.38 | -0.28 |
| ECMWF-driven | 12–24 h | 13200 | 0.06 | 101.19 | 0.35 | -0.2 |
| ECMWF-driven | 1–2 days | 25872 | 0.02 | 100.44 | 0.39 | -0.02 |
| ECMWF-driven | 2–4 days | 49368 | -0.1 | 97.95 | 0.5 | -0.39 |
| NOAA-driven | 0–12 h | 13464 | -1.3 | 73.51 | 1.31 | -0.28 |
| NOAA-driven | 12–24 h | 13200 | -1.31 | 72.87 | 1.33 | -0.35 |
| NOAA-driven | 1–2 days | 25872 | -1.29 | 72.09 | 1.31 | -0.09 |
| NOAA-driven | 2–4 days | 49368 | -1.29 | 72.18 | 1.35 | 0.04 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
