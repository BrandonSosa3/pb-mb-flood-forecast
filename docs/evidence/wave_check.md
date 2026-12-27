# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-27 07:59 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
87 forecast snapshots, 86 with results so far, 347,028 matched
point-hours, Fri Nov 13 4 PM – Sat Dec 26 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 173514 | -0.04 | 99.15 | 0.44 | -0.32 |
| NOAA-driven | 173514 | -1.25 | 71.32 | 1.29 | -0.18 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.5 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 43383 | -0.3 | 95.7 | 0.75 | 0.09 |
| NOAA-driven | 43383 | -1.6 | 76.67 | 1.68 | -0.01 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 22704 | 0.07 | 101.66 | 0.4 | -0.29 |
| ECMWF-driven | 12–24 h | 22440 | 0.04 | 100.82 | 0.39 | -0.25 |
| ECMWF-driven | 1–2 days | 44088 | -0.02 | 99.47 | 0.41 | -0.19 |
| ECMWF-driven | 2–4 days | 84282 | -0.09 | 97.85 | 0.49 | -0.42 |
| NOAA-driven | 0–12 h | 22704 | -1.27 | 71.65 | 1.28 | -0.27 |
| NOAA-driven | 12–24 h | 22440 | -1.27 | 71.24 | 1.29 | -0.33 |
| NOAA-driven | 1–2 days | 44088 | -1.25 | 71.09 | 1.27 | -0.17 |
| NOAA-driven | 2–4 days | 84282 | -1.25 | 71.37 | 1.3 | -0.12 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
