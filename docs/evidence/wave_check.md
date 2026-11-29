# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-11-29 09:37 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
34 forecast snapshots, 33 with results so far, 123,684 matched
point-hours, Fri Nov 13 4 PM – Sat Nov 28 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 61842 | 0.04 | 100.83 | 0.39 | -0.21 |
| NOAA-driven | 61842 | -1.34 | 71.97 | 1.36 | 0.07 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 6.0 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 15472 | -0.23 | 96.88 | 0.58 | -0.04 |
| NOAA-driven | 15472 | -1.82 | 75.38 | 1.84 | -0.17 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 8646 | 0.1 | 102.03 | 0.35 | -0.24 |
| ECMWF-driven | 12–24 h | 8382 | 0.08 | 101.61 | 0.3 | -0.14 |
| ECMWF-driven | 1–2 days | 15972 | 0.04 | 100.74 | 0.32 | 0.07 |
| ECMWF-driven | 2–4 days | 28842 | 0.01 | 100.25 | 0.45 | -0.37 |
| NOAA-driven | 0–12 h | 8646 | -1.32 | 74.07 | 1.33 | -0.21 |
| NOAA-driven | 12–24 h | 8382 | -1.36 | 72.44 | 1.37 | -0.24 |
| NOAA-driven | 1–2 days | 15972 | -1.32 | 71.92 | 1.33 | -0.02 |
| NOAA-driven | 2–4 days | 28842 | -1.35 | 71.17 | 1.37 | 0.29 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
