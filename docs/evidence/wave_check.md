# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-14 05:00 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
60 forecast snapshots, 59 with results so far, 235,356 matched
point-hours, Fri Nov 13 4 PM – Sun Dec 13 7 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 117678 | 0.01 | 100.31 | 0.44 | -0.39 |
| NOAA-driven | 117678 | -1.3 | 71.55 | 1.34 | -0.21 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.6 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 29422 | -0.22 | 96.8 | 0.67 | 0.15 |
| NOAA-driven | 29422 | -1.55 | 77.69 | 1.63 | 0.05 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 15576 | 0.13 | 102.79 | 0.39 | -0.41 |
| ECMWF-driven | 12–24 h | 15312 | 0.08 | 101.79 | 0.36 | -0.31 |
| ECMWF-driven | 1–2 days | 29766 | 0.05 | 101.11 | 0.41 | -0.17 |
| ECMWF-driven | 2–4 days | 57024 | -0.06 | 98.77 | 0.5 | -0.52 |
| NOAA-driven | 0–12 h | 15576 | -1.32 | 72.28 | 1.33 | -0.36 |
| NOAA-driven | 12–24 h | 15312 | -1.32 | 71.73 | 1.35 | -0.41 |
| NOAA-driven | 1–2 days | 29766 | -1.3 | 71.36 | 1.31 | -0.21 |
| NOAA-driven | 2–4 days | 57024 | -1.3 | 71.38 | 1.35 | -0.11 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
