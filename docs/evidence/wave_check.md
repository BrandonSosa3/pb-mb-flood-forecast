# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2027-01-01 21:16 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
98 forecast snapshots, 97 with results so far, 392,700 matched
point-hours, Fri Nov 13 4 PM – Fri Jan 01 10 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 196350 | -0.04 | 99.17 | 0.44 | -0.2 |
| NOAA-driven | 196350 | -1.26 | 72.48 | 1.3 | -0.14 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 5.8 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 49090 | -0.29 | 95.99 | 0.72 | 0.27 |
| NOAA-driven | 49090 | -1.65 | 76.95 | 1.72 | 0.02 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 25608 | 0.04 | 100.75 | 0.4 | -0.2 |
| ECMWF-driven | 12–24 h | 25344 | 0.02 | 100.4 | 0.39 | -0.14 |
| ECMWF-driven | 1–2 days | 49896 | -0.02 | 99.62 | 0.4 | -0.08 |
| ECMWF-driven | 2–4 days | 95502 | -0.08 | 98.18 | 0.49 | -0.27 |
| NOAA-driven | 0–12 h | 25608 | -1.3 | 72.17 | 1.31 | -0.22 |
| NOAA-driven | 12–24 h | 25344 | -1.28 | 72.09 | 1.3 | -0.26 |
| NOAA-driven | 1–2 days | 49896 | -1.25 | 72.23 | 1.27 | -0.13 |
| NOAA-driven | 2–4 days | 95502 | -1.24 | 72.8 | 1.31 | -0.08 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
