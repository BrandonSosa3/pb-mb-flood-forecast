# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-15 11:21 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
62 forecast snapshots, 61 with results so far, 244,596 matched
point-hours, Fri Nov 13 4 PM – Tue Dec 15 1 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 122298 | 0.02 | 100.41 | 0.43 | -0.43 |
| NOAA-driven | 122298 | -1.29 | 71.33 | 1.32 | -0.09 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.6 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 30584 | -0.22 | 96.85 | 0.66 | 0.14 |
| NOAA-driven | 30584 | -1.54 | 77.66 | 1.62 | 0.04 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 16104 | 0.13 | 102.85 | 0.38 | -0.43 |
| ECMWF-driven | 12–24 h | 15972 | 0.09 | 101.88 | 0.35 | -0.35 |
| ECMWF-driven | 1–2 days | 31152 | 0.06 | 101.26 | 0.4 | -0.23 |
| ECMWF-driven | 2–4 days | 59070 | -0.05 | 98.85 | 0.49 | -0.55 |
| NOAA-driven | 0–12 h | 16104 | -1.31 | 72.07 | 1.32 | -0.24 |
| NOAA-driven | 12–24 h | 15972 | -1.31 | 71.47 | 1.33 | -0.28 |
| NOAA-driven | 1–2 days | 31152 | -1.28 | 71.09 | 1.29 | -0.09 |
| NOAA-driven | 2–4 days | 59070 | -1.28 | 71.2 | 1.33 | -0.01 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
