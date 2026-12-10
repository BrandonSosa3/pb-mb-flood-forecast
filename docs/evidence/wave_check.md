# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-10 16:09 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
54 forecast snapshots, 53 with results so far, 210,804 matched
point-hours, Fri Nov 13 4 PM – Thu Dec 10 4 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 105402 | -0.03 | 99.44 | 0.43 | -0.26 |
| NOAA-driven | 105402 | -1.31 | 72.08 | 1.34 | -0.1 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.8 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 26351 | -0.25 | 96.48 | 0.69 | 0.17 |
| NOAA-driven | 26351 | -1.59 | 77.59 | 1.66 | 0.05 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 13926 | 0.1 | 101.96 | 0.37 | -0.27 |
| ECMWF-driven | 12–24 h | 13728 | 0.05 | 101.07 | 0.34 | -0.2 |
| ECMWF-driven | 1–2 days | 26664 | 0.02 | 100.36 | 0.39 | -0.03 |
| ECMWF-driven | 2–4 days | 51084 | -0.1 | 97.77 | 0.5 | -0.39 |
| NOAA-driven | 0–12 h | 13926 | -1.31 | 73.15 | 1.32 | -0.28 |
| NOAA-driven | 12–24 h | 13728 | -1.32 | 72.49 | 1.34 | -0.36 |
| NOAA-driven | 1–2 days | 26664 | -1.3 | 71.86 | 1.32 | -0.1 |
| NOAA-driven | 2–4 days | 51084 | -1.3 | 71.78 | 1.36 | 0.02 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
