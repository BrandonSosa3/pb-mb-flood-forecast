# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-18 18:46 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
70 forecast snapshots, 69 with results so far, 273,108 matched
point-hours, Fri Nov 13 4 PM – Fri Dec 18 7 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 136554 | 0.0 | 100.01 | 0.42 | -0.41 |
| NOAA-driven | 136554 | -1.25 | 70.96 | 1.28 | -0.11 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.4 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 34140 | -0.21 | 96.92 | 0.65 | 0.13 |
| NOAA-driven | 34140 | -1.54 | 77.29 | 1.62 | 0.04 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 18150 | 0.1 | 102.34 | 0.37 | -0.42 |
| ECMWF-driven | 12–24 h | 17886 | 0.06 | 101.4 | 0.35 | -0.34 |
| ECMWF-driven | 1–2 days | 34914 | 0.03 | 100.63 | 0.39 | -0.23 |
| ECMWF-driven | 2–4 days | 65604 | -0.06 | 98.62 | 0.46 | -0.52 |
| NOAA-driven | 0–12 h | 18150 | -1.26 | 71.73 | 1.27 | -0.25 |
| NOAA-driven | 12–24 h | 17886 | -1.26 | 71.21 | 1.28 | -0.29 |
| NOAA-driven | 1–2 days | 34914 | -1.25 | 70.61 | 1.26 | -0.11 |
| NOAA-driven | 2–4 days | 65604 | -1.25 | 70.85 | 1.29 | -0.02 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
