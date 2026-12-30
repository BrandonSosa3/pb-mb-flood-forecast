# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-30 08:49 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
93 forecast snapshots, 92 with results so far, 371,580 matched
point-hours, Fri Nov 13 4 PM – Tue Dec 29 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 185790 | -0.02 | 99.53 | 0.44 | -0.25 |
| NOAA-driven | 185790 | -1.22 | 72.4 | 1.26 | -0.14 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.5 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 46450 | -0.26 | 96.26 | 0.74 | 0.13 |
| NOAA-driven | 46450 | -1.55 | 77.5 | 1.63 | 0.01 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 24222 | 0.06 | 101.37 | 0.4 | -0.24 |
| ECMWF-driven | 12–24 h | 24024 | 0.04 | 100.91 | 0.38 | -0.18 |
| ECMWF-driven | 1–2 days | 47190 | -0.01 | 99.83 | 0.41 | -0.12 |
| ECMWF-driven | 2–4 days | 90354 | -0.07 | 98.49 | 0.49 | -0.33 |
| NOAA-driven | 0–12 h | 24222 | -1.26 | 71.97 | 1.28 | -0.24 |
| NOAA-driven | 12–24 h | 24024 | -1.25 | 71.94 | 1.27 | -0.29 |
| NOAA-driven | 1–2 days | 47190 | -1.22 | 71.98 | 1.24 | -0.15 |
| NOAA-driven | 2–4 days | 90354 | -1.2 | 72.85 | 1.26 | -0.07 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
