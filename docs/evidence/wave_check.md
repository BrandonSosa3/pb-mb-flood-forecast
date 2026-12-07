# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-07 10:43 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
49 forecast snapshots, 48 with results so far, 188,628 matched
point-hours, Fri Nov 13 4 PM – Mon Dec 07 1 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 94314 | 0.01 | 100.23 | 0.43 | -0.25 |
| NOAA-driven | 94314 | -1.25 | 73.68 | 1.29 | -0.04 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 6.0 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 23585 | -0.27 | 96.25 | 0.71 | 0.19 |
| NOAA-driven | 23585 | -1.62 | 77.69 | 1.68 | 0.02 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 12672 | 0.13 | 102.71 | 0.37 | -0.28 |
| ECMWF-driven | 12–24 h | 12408 | 0.1 | 101.95 | 0.33 | -0.2 |
| ECMWF-driven | 1–2 days | 24024 | 0.05 | 101.07 | 0.39 | -0.0 |
| ECMWF-driven | 2–4 days | 45210 | -0.07 | 98.55 | 0.49 | -0.39 |
| NOAA-driven | 0–12 h | 12672 | -1.26 | 74.6 | 1.27 | -0.23 |
| NOAA-driven | 12–24 h | 12408 | -1.27 | 73.91 | 1.3 | -0.33 |
| NOAA-driven | 1–2 days | 24024 | -1.25 | 73.26 | 1.27 | -0.06 |
| NOAA-driven | 2–4 days | 45210 | -1.24 | 73.56 | 1.3 | 0.1 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
