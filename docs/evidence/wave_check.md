# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-05 09:57 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
45 forecast snapshots, 44 with results so far, 172,524 matched
point-hours, Fri Nov 13 4 PM – Fri Dec 04 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 86262 | 0.02 | 100.46 | 0.45 | -0.15 |
| NOAA-driven | 86262 | -1.23 | 74.47 | 1.27 | 0.01 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 6.1 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 21567 | -0.3 | 95.93 | 0.73 | 0.22 |
| NOAA-driven | 21567 | -1.66 | 77.43 | 1.71 | 0.03 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 11550 | 0.14 | 102.82 | 0.39 | -0.2 |
| ECMWF-driven | 12–24 h | 11352 | 0.1 | 102.01 | 0.35 | -0.1 |
| ECMWF-driven | 1–2 days | 22110 | 0.06 | 101.3 | 0.41 | 0.08 |
| ECMWF-driven | 2–4 days | 41250 | -0.05 | 98.85 | 0.51 | -0.28 |
| NOAA-driven | 0–12 h | 11550 | -1.23 | 75.66 | 1.24 | -0.19 |
| NOAA-driven | 12–24 h | 11352 | -1.24 | 74.92 | 1.27 | -0.3 |
| NOAA-driven | 1–2 days | 22110 | -1.23 | 74.11 | 1.25 | -0.03 |
| NOAA-driven | 2–4 days | 41250 | -1.22 | 74.18 | 1.29 | 0.18 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
