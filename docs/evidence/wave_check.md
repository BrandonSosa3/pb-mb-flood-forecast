# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-11 17:21 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
55 forecast snapshots, 54 with results so far, 217,932 matched
point-hours, Fri Nov 13 4 PM – Fri Dec 11 7 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 108966 | -0.03 | 99.26 | 0.43 | -0.25 |
| NOAA-driven | 108966 | -1.32 | 71.65 | 1.35 | -0.11 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.7 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 27247 | -0.24 | 96.58 | 0.69 | 0.17 |
| NOAA-driven | 27247 | -1.58 | 77.61 | 1.65 | 0.06 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 14256 | 0.09 | 101.85 | 0.37 | -0.27 |
| ECMWF-driven | 12–24 h | 14256 | 0.04 | 100.93 | 0.34 | -0.18 |
| ECMWF-driven | 1–2 days | 27720 | 0.0 | 100.09 | 0.39 | -0.03 |
| ECMWF-driven | 2–4 days | 52734 | -0.11 | 97.62 | 0.49 | -0.38 |
| NOAA-driven | 0–12 h | 14256 | -1.32 | 72.85 | 1.33 | -0.29 |
| NOAA-driven | 12–24 h | 14256 | -1.33 | 72.02 | 1.36 | -0.36 |
| NOAA-driven | 1–2 days | 27720 | -1.31 | 71.36 | 1.33 | -0.12 |
| NOAA-driven | 2–4 days | 52734 | -1.32 | 71.36 | 1.37 | 0.01 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
