# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-02 23:34 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
41 forecast snapshots, 40 with results so far, 153,516 matched
point-hours, Fri Nov 13 4 PM – Wed Dec 02 1 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 76758 | 0.02 | 100.49 | 0.42 | -0.19 |
| NOAA-driven | 76758 | -1.22 | 74.05 | 1.25 | -0.04 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 6.0 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 19193 | -0.36 | 95.1 | 0.69 | 0.09 |
| NOAA-driven | 19193 | -1.69 | 77.08 | 1.74 | -0.18 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 10494 | 0.11 | 102.12 | 0.37 | -0.24 |
| ECMWF-driven | 12–24 h | 10296 | 0.08 | 101.66 | 0.32 | -0.12 |
| ECMWF-driven | 1–2 days | 19536 | 0.04 | 100.88 | 0.36 | 0.05 |
| ECMWF-driven | 2–4 days | 36432 | -0.03 | 99.43 | 0.5 | -0.31 |
| NOAA-driven | 0–12 h | 10494 | -1.23 | 75.49 | 1.24 | -0.26 |
| NOAA-driven | 12–24 h | 10296 | -1.23 | 74.93 | 1.26 | -0.3 |
| NOAA-driven | 1–2 days | 19536 | -1.21 | 73.92 | 1.23 | -0.09 |
| NOAA-driven | 2–4 days | 36432 | -1.23 | 73.4 | 1.27 | 0.13 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
