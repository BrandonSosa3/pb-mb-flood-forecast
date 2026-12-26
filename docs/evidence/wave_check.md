# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-12-26 07:59 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
85 forecast snapshots, 84 with results so far, 338,580 matched
point-hours, Fri Nov 13 4 PM – Fri Dec 25 10 PM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 169290 | -0.04 | 99.1 | 0.45 | -0.34 |
| NOAA-driven | 169290 | -1.26 | 71.19 | 1.3 | -0.17 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.6 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 42328 | -0.3 | 95.68 | 0.75 | 0.09 |
| NOAA-driven | 42328 | -1.61 | 76.75 | 1.68 | -0.01 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 22176 | 0.08 | 101.72 | 0.4 | -0.31 |
| ECMWF-driven | 12–24 h | 21912 | 0.04 | 100.86 | 0.39 | -0.26 |
| ECMWF-driven | 1–2 days | 43032 | -0.02 | 99.45 | 0.42 | -0.2 |
| ECMWF-driven | 2–4 days | 82170 | -0.1 | 97.73 | 0.5 | -0.45 |
| NOAA-driven | 0–12 h | 22176 | -1.28 | 71.45 | 1.29 | -0.26 |
| NOAA-driven | 12–24 h | 21912 | -1.28 | 71.07 | 1.3 | -0.32 |
| NOAA-driven | 1–2 days | 43032 | -1.25 | 70.99 | 1.27 | -0.17 |
| NOAA-driven | 2–4 days | 82170 | -1.26 | 71.24 | 1.31 | -0.11 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
