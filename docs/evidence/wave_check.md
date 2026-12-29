# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-29 08:58 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
91 forecast snapshots, 90 with results so far, 363,264 matched
point-hours, Fri Nov 13 4 PM – Mon Dec 28 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 181632 | -0.03 | 99.41 | 0.44 | -0.27 |
| NOAA-driven | 181632 | -1.22 | 71.96 | 1.26 | -0.15 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.4 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 45413 | -0.28 | 95.85 | 0.74 | 0.09 |
| NOAA-driven | 45413 | -1.59 | 76.64 | 1.67 | -0.0 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 23694 | 0.07 | 101.59 | 0.39 | -0.26 |
| ECMWF-driven | 12–24 h | 23496 | 0.04 | 100.88 | 0.38 | -0.2 |
| ECMWF-driven | 1–2 days | 46200 | -0.01 | 99.7 | 0.4 | -0.14 |
| ECMWF-driven | 2–4 days | 88242 | -0.08 | 98.26 | 0.48 | -0.36 |
| NOAA-driven | 0–12 h | 23694 | -1.26 | 71.85 | 1.27 | -0.25 |
| NOAA-driven | 12–24 h | 23496 | -1.25 | 71.6 | 1.27 | -0.3 |
| NOAA-driven | 1–2 days | 46200 | -1.22 | 71.72 | 1.24 | -0.15 |
| NOAA-driven | 2–4 days | 88242 | -1.21 | 72.21 | 1.27 | -0.08 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
