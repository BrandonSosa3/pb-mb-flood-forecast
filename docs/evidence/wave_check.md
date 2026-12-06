# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-06 09:39 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
47 forecast snapshots, 46 with results so far, 180,180 matched
point-hours, Fri Nov 13 4 PM – Sat Dec 05 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 90090 | 0.02 | 100.44 | 0.44 | -0.24 |
| NOAA-driven | 90090 | -1.24 | 74.2 | 1.28 | -0.01 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 6.0 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 22525 | -0.28 | 96.11 | 0.72 | 0.2 |
| NOAA-driven | 22525 | -1.64 | 77.54 | 1.69 | 0.03 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 12078 | 0.14 | 102.81 | 0.38 | -0.29 |
| ECMWF-driven | 12–24 h | 11814 | 0.1 | 102.04 | 0.34 | -0.2 |
| ECMWF-driven | 1–2 days | 22902 | 0.06 | 101.25 | 0.4 | 0.01 |
| ECMWF-driven | 2–4 days | 43296 | -0.05 | 98.86 | 0.5 | -0.37 |
| NOAA-driven | 0–12 h | 12078 | -1.25 | 75.19 | 1.26 | -0.21 |
| NOAA-driven | 12–24 h | 11814 | -1.26 | 74.51 | 1.29 | -0.32 |
| NOAA-driven | 1–2 days | 22902 | -1.24 | 73.81 | 1.26 | -0.03 |
| NOAA-driven | 2–4 days | 43296 | -1.23 | 74.02 | 1.3 | 0.14 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
