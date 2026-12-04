# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-04 02:40 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
43 forecast snapshots, 42 with results so far, 162,624 matched
point-hours, Fri Nov 13 4 PM – Thu Dec 03 4 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 81312 | 0.05 | 101.0 | 0.44 | -0.18 |
| NOAA-driven | 81312 | -1.23 | 74.22 | 1.26 | -0.01 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 6.1 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 20331 | -0.29 | 96.1 | 0.74 | 0.22 |
| NOAA-driven | 20331 | -1.69 | 77.31 | 1.72 | 0.01 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 11022 | 0.14 | 102.85 | 0.39 | -0.21 |
| ECMWF-driven | 12–24 h | 10824 | 0.12 | 102.41 | 0.35 | -0.13 |
| ECMWF-driven | 1–2 days | 20922 | 0.1 | 102.07 | 0.4 | 0.05 |
| ECMWF-driven | 2–4 days | 38544 | -0.03 | 99.43 | 0.5 | -0.31 |
| NOAA-driven | 0–12 h | 11022 | -1.23 | 75.7 | 1.24 | -0.2 |
| NOAA-driven | 12–24 h | 10824 | -1.24 | 74.94 | 1.27 | -0.27 |
| NOAA-driven | 1–2 days | 20922 | -1.2 | 74.49 | 1.22 | -0.04 |
| NOAA-driven | 2–4 days | 38544 | -1.25 | 73.41 | 1.28 | 0.14 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
