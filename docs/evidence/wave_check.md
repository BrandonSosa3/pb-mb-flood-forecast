# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-08 12:35 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
50 forecast snapshots, 49 with results so far, 195,888 matched
point-hours, Fri Nov 13 4 PM – Tue Dec 08 1 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 97944 | -0.0 | 99.93 | 0.43 | -0.24 |
| NOAA-driven | 97944 | -1.26 | 73.21 | 1.3 | -0.05 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.9 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 24486 | -0.27 | 96.31 | 0.71 | 0.19 |
| NOAA-driven | 24486 | -1.6 | 77.75 | 1.67 | 0.03 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 12936 | 0.12 | 102.43 | 0.38 | -0.29 |
| ECMWF-driven | 12–24 h | 12936 | 0.07 | 101.52 | 0.34 | -0.19 |
| ECMWF-driven | 1–2 days | 25080 | 0.03 | 100.71 | 0.39 | -0.01 |
| ECMWF-driven | 2–4 days | 46992 | -0.08 | 98.33 | 0.49 | -0.37 |
| NOAA-driven | 0–12 h | 12936 | -1.27 | 74.31 | 1.28 | -0.25 |
| NOAA-driven | 12–24 h | 12936 | -1.29 | 73.36 | 1.31 | -0.33 |
| NOAA-driven | 1–2 days | 25080 | -1.27 | 72.68 | 1.29 | -0.07 |
| NOAA-driven | 2–4 days | 46992 | -1.25 | 73.12 | 1.31 | 0.09 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
