# Wave check: logged forecasts vs what happened

_Rewritten by `pipeline/verify_forecasts.py` on 2026-11-28 21:41 UTC. Do not edit by hand._

"What happened" = CDIP MOP nowcast (same model and points, driven by measured buoys).
33 forecast snapshots, 32 with results so far, 119,988 matched
point-hours, Fri Nov 13 4 PM – Sat Nov 28 10 AM PT. Heights are significant wave height at ~10 m depth, feet.

- **bias**: average forecast minus actual (negative = forecast too small)
- **ratio**: forecast as a percent of actual (100% = right on average)
- **error**: average size of the miss, either direction

## Overall
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 59994 | 0.02 | 100.44 | 0.38 | -0.21 |
| NOAA-driven | 59994 | -1.38 | 71.31 | 1.39 | 0.08 |

## Bigger-wave hours only (top quarter of actual heights, ≥ 6.0 ft)
| model_name | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|
| ECMWF-driven | 15004 | -0.25 | 96.68 | 0.58 | -0.04 |
| NOAA-driven | 15004 | -1.84 | 75.34 | 1.85 | -0.18 |

## By how far ahead the forecast was made
| model_name | lead | pairs | bias_ft | ratio_pct | error_ft | period_bias_s |
|---|---|---|---|---|---|---|
| ECMWF-driven | 0–12 h | 8382 | 0.08 | 101.59 | 0.34 | -0.24 |
| ECMWF-driven | 12–24 h | 8118 | 0.06 | 101.16 | 0.29 | -0.14 |
| ECMWF-driven | 1–2 days | 15444 | 0.01 | 100.29 | 0.31 | 0.08 |
| ECMWF-driven | 2–4 days | 28050 | -0.0 | 99.93 | 0.45 | -0.37 |
| NOAA-driven | 0–12 h | 8382 | -1.36 | 73.42 | 1.37 | -0.21 |
| NOAA-driven | 12–24 h | 8118 | -1.41 | 71.76 | 1.41 | -0.24 |
| NOAA-driven | 1–2 days | 15444 | -1.36 | 71.19 | 1.37 | -0.01 |
| NOAA-driven | 2–4 days | 28050 | -1.39 | 70.56 | 1.4 | 0.31 |

## Caveats
- Very little data yet (logging started 2026-11-13); this becomes meaningful after a few weeks and
  several swells. Do not tune the model on one swell.
- The nowcast is itself a model (driven by buoys), not a direct measurement at each stretch.
