# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-31 08:46 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
95 forecast snapshots, 94 with results so far, 380,028 matched
point-hours, Fri Nov 13 4 PM – Wed Dec 30 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 190014 | -0.02 | 99.46 | 0.44 | -0.23 |
| NOAA-driven | 190014 | -1.23 | 72.47 | 1.27 | -0.15 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.6 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 47510 | -0.25 | 96.34 | 0.72 | 0.18 |
| NOAA-driven | 47510 | -1.56 | 77.45 | 1.65 | -0.03 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 24816 | 0.06 | 101.26 | 0.4 | -0.22 |
| ECMWF-driven | 12–24 h | 24552 | 0.04 | 100.81 | 0.38 | -0.16 |
| ECMWF-driven | 1–2 days | 48246 | -0.01 | 99.84 | 0.4 | -0.11 |
| ECMWF-driven | 2–4 days | 92400 | -0.07 | 98.4 | 0.49 | -0.31 |
| NOAA-driven | 0–12 h | 24816 | -1.28 | 72.05 | 1.29 | -0.24 |
| NOAA-driven | 12–24 h | 24552 | -1.26 | 71.96 | 1.28 | -0.29 |
| NOAA-driven | 1–2 days | 48246 | -1.23 | 72.05 | 1.25 | -0.16 |
| NOAA-driven | 2–4 days | 92400 | -1.2 | 72.94 | 1.27 | -0.09 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
