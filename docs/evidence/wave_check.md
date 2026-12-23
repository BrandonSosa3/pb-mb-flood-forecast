# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-23 08:02 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
79 forecast snapshots, 78 with results so far, 313,632 matched
point-hours, Fri Nov 13 4 PM – Tue Dec 22 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 156816 | -0.05 | 98.8 | 0.47 | -0.37 |
| NOAA-driven | 156816 | -1.3 | 71.11 | 1.34 | -0.14 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.7 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 39205 | -0.31 | 95.63 | 0.77 | 0.11 |
| NOAA-driven | 39205 | -1.62 | 76.91 | 1.69 | 0.01 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 20592 | 0.07 | 101.42 | 0.42 | -0.35 |
| ECMWF-driven | 12–24 h | 20328 | 0.02 | 100.53 | 0.4 | -0.29 |
| ECMWF-driven | 1–2 days | 39798 | -0.04 | 99.16 | 0.43 | -0.21 |
| ECMWF-driven | 2–4 days | 76098 | -0.12 | 97.41 | 0.52 | -0.48 |
| NOAA-driven | 0–12 h | 20592 | -1.32 | 71.46 | 1.33 | -0.25 |
| NOAA-driven | 12–24 h | 20328 | -1.32 | 71.02 | 1.34 | -0.3 |
| NOAA-driven | 1–2 days | 39798 | -1.3 | 70.9 | 1.31 | -0.14 |
| NOAA-driven | 2–4 days | 76098 | -1.3 | 71.14 | 1.35 | -0.06 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
