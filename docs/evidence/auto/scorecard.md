# Automatic scorecard

_Rewritten by `pipeline/auto_verify.py` on 2027-01-02 08:40 UTC. Do not edit by hand._

Every saved forecast is compared with what happened, using evidence collected automatically: measured rain and water level, City Get It Done flood reports, NWS storm reports and local news. Rules are in the script.

**22 right · 48 close · 1 missed · 1 false alarms**, plus 78 coast days not scored (no reports either way). 13 rain scores rest on zero City reports (weak evidence).

| Day | What | We said | Observed | Result | Evidence |
|---|---|---|---|---|---|
| 2027-01-01 | Rain: Pacific Beach | Moderate | Major | close (prelim.) | 2.71 in of rain at San Diego airport (heaviest 6 hours 2.06 in). 12 City flood reports in Pacific Beach, 1 NWS storm report, 1 news story. |
| 2027-01-01 | Rain: Mission Beach | Moderate | Minor | close (prelim.) | 2.71 in of rain at San Diego airport (heaviest 6 hours 2.06 in). 2 City flood reports in Mission Beach. |
| 2027-01-01 | Rain: La Jolla | Moderate | Low | false alarm (prelim.) | 2.71 in of rain at San Diego airport (heaviest 6 hours 2.06 in). No flood reports from La Jolla to the City, NWS or local news. |
| 2027-01-01 | Coast: Pacific Beach | Minor | Minor | right (prelim.) | Mission Bay peaked at 6.8 ft. 0 City flood reports in Pacific Beach on a high-tide day, 1 news story. |
| 2027-01-01 | Coast: Mission Beach | Moderate | No reports | unverified (prelim.) | Mission Bay peaked at 6.8 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2027-01-01 | Coast: Crown Point | Low | Minor | close (prelim.) | Mission Bay peaked at 6.8 ft. 0 City flood reports in Crown Point on a high-tide day, 1 news story. |
| 2026-12-31 | Rain: Pacific Beach | Minor | Minor | right (prelim.) | 0.11 in of rain at San Diego airport (heaviest 6 hours 0.04 in). 0 City flood reports in Pacific Beach, 1 news story. |
| 2026-12-31 | Rain: Mission Beach | Minor | Low | close (prelim.) | 0.11 in of rain at San Diego airport (heaviest 6 hours 0.04 in). No flood reports from Mission Beach to the City, NWS or local news. |
| 2026-12-31 | Rain: La Jolla | Minor | Low | close (prelim.) | 0.11 in of rain at San Diego airport (heaviest 6 hours 0.04 in). No flood reports from La Jolla to the City, NWS or local news. |
| 2026-12-31 | Coast: Pacific Beach | Low | Minor | close (prelim.) | Mission Bay peaked at 6.2 ft. 0 City flood reports in Pacific Beach on a high-tide day, 1 news story. |
| 2026-12-31 | Coast: Mission Beach | Minor | No reports | unverified (prelim.) | Mission Bay peaked at 6.2 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-31 | Coast: Crown Point | Low | Minor | close (prelim.) | Mission Bay peaked at 6.2 ft. 0 City flood reports in Crown Point on a high-tide day, 1 news story. |
| 2026-12-30 | Rain: Pacific Beach | Low | Low | right | 0.10 in of rain at San Diego airport (heaviest 6 hours 0.08 in). No flood reports from Pacific Beach to the City, NWS or local news. |
| 2026-12-30 | Rain: Mission Beach | Low | Low | right | 0.10 in of rain at San Diego airport (heaviest 6 hours 0.08 in). No flood reports from Mission Beach to the City, NWS or local news. |
| 2026-12-30 | Rain: La Jolla | Low | Low | right | 0.10 in of rain at San Diego airport (heaviest 6 hours 0.08 in). No flood reports from La Jolla to the City, NWS or local news. |
| 2026-12-30 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 5.9 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-30 | Coast: Mission Beach | Low | No reports | unverified | Mission Bay peaked at 5.9 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-30 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 5.9 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-29 | Rain: Pacific Beach | Low | Low | right | 0.32 in of rain at San Diego airport (heaviest 6 hours 0.32 in). No flood reports from Pacific Beach to the City, NWS or local news. |
| 2026-12-29 | Rain: Mission Beach | Low | Minor | close | 0.32 in of rain at San Diego airport (heaviest 6 hours 0.32 in). 0 City flood reports in Mission Beach, 1 news story. |
| 2026-12-29 | Rain: La Jolla | Low | Low | right | 0.32 in of rain at San Diego airport (heaviest 6 hours 0.32 in). No flood reports from La Jolla to the City, NWS or local news. |
| 2026-12-29 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 5.4 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-29 | Coast: Mission Beach | Low | No reports | unverified | Mission Bay peaked at 5.4 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-29 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 5.4 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-28 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 6.0 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-28 | Coast: Mission Beach | Low | Minor | close | Mission Bay peaked at 6.0 ft. 0 City flood reports in Mission Beach on a high-tide day, 1 news story. |
| 2026-12-28 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 6.0 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-27 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 6.6 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-27 | Coast: Mission Beach | Minor | Minor | right | Mission Bay peaked at 6.6 ft. 0 City flood reports in Mission Beach on a high-tide day, 2 news stories. |
| 2026-12-27 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 6.6 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-26 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.3 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-26 | Coast: Mission Beach | Moderate | Minor | close | Mission Bay peaked at 7.3 ft. 0 City flood reports in Mission Beach on a high-tide day, 1 news story. |
| 2026-12-26 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 7.3 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-25 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 8.0 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-25 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 8.0 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-25 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 8.0 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-24 | Coast: Pacific Beach | Moderate | No reports | unverified | Mission Bay peaked at 8.0 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-24 | Coast: Mission Beach | Moderate | Minor | close | Mission Bay peaked at 8.0 ft. 0 City flood reports in Mission Beach on a high-tide day, 1 news story. |
| 2026-12-24 | Coast: Crown Point | Minor | No reports | unverified | Mission Bay peaked at 8.0 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-23 | Coast: Pacific Beach | Moderate | No reports | unverified | Mission Bay peaked at 8.0 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-23 | Coast: Mission Beach | Moderate | Minor | close | Mission Bay peaked at 8.0 ft. 0 City flood reports in Mission Beach on a high-tide day, 2 news stories. |
| 2026-12-23 | Coast: Crown Point | Minor | No reports | unverified | Mission Bay peaked at 8.0 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-22 | Coast: Pacific Beach | Moderate | No reports | unverified | Mission Bay peaked at 7.8 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-22 | Coast: Mission Beach | Moderate | Minor | close | Mission Bay peaked at 7.8 ft. 0 City flood reports in Mission Beach on a high-tide day, 2 news stories. |
| 2026-12-22 | Coast: Crown Point | Minor | No reports | unverified | Mission Bay peaked at 7.8 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-21 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.8 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-21 | Coast: Mission Beach | Minor | Minor | right | Mission Bay peaked at 7.8 ft. 1 City flood report in Mission Beach on a high-tide day, 2 news stories. |
| 2026-12-21 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 7.8 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-20 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.1 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-20 | Coast: Mission Beach | Moderate | Minor | close | Mission Bay peaked at 7.1 ft. 1 City flood report in Mission Beach on a high-tide day, 1 news story. |
| 2026-12-20 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 7.1 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-19 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 6.6 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-19 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 6.6 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-19 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 6.6 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-18 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 6.1 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-18 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 6.1 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-18 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 6.1 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-17 | Coast: Pacific Beach | Low | Minor | close | Mission Bay peaked at 5.6 ft. 0 City flood reports in Pacific Beach on a high-tide day, 1 news story. |
| 2026-12-17 | Coast: Mission Beach | Low | Minor | close | Mission Bay peaked at 5.6 ft. 0 City flood reports in Mission Beach on a high-tide day, 1 news story. |
| 2026-12-17 | Coast: Crown Point | Low | Minor | close | Mission Bay peaked at 5.6 ft. 0 City flood reports in Crown Point on a high-tide day, 1 news story. |
| 2026-12-16 | Coast: Pacific Beach | Low | Minor | close | Mission Bay peaked at 5.2 ft. 0 City flood reports in Pacific Beach on a high-tide day, 1 news story. |
| 2026-12-16 | Coast: Mission Beach | Low | Minor | close | Mission Bay peaked at 5.2 ft. 0 City flood reports in Mission Beach on a high-tide day, 1 news story. |
| 2026-12-16 | Coast: Crown Point | Low | Minor | close | Mission Bay peaked at 5.2 ft. 0 City flood reports in Crown Point on a high-tide day, 1 news story. |
| 2026-12-13 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 6.0 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-12 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 6.7 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-11 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 6.9 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-10 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.1 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-10 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 7.1 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-09 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.0 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-09 | Coast: Mission Beach | Moderate | No reports | unverified | Mission Bay peaked at 7.0 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-08 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.2 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-08 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 7.2 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-07 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.4 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-07 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 7.4 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-06 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.3 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-06 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 7.3 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-05 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.1 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-05 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 7.1 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-04 | Rain: Pacific Beach | Low | Low | right | 0.21 in of rain at San Diego airport (heaviest 6 hours 0.21 in). No flood reports from Pacific Beach to the City, NWS or local news. |
| 2026-12-04 | Rain: Mission Beach | Low | Minor | close | 0.21 in of rain at San Diego airport (heaviest 6 hours 0.21 in). 1 City flood report in Mission Beach. |
| 2026-12-04 | Rain: La Jolla | Low | Minor | close | 0.21 in of rain at San Diego airport (heaviest 6 hours 0.21 in). 2 City flood reports in La Jolla, 1 news story. |
| 2026-12-04 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 7.0 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-03 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 6.7 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-03 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 6.7 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-03 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 6.7 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-02 | Rain: Pacific Beach | Low | Minor | close | 0.30 in of rain at San Diego airport (heaviest 6 hours 0.20 in). 1 City flood report in Pacific Beach. |
| 2026-12-02 | Rain: Mission Beach | Low | Minor | close | 0.30 in of rain at San Diego airport (heaviest 6 hours 0.20 in). 2 City flood reports in Mission Beach. |
| 2026-12-02 | Rain: La Jolla | Low | Moderate | missed | 0.30 in of rain at San Diego airport (heaviest 6 hours 0.20 in). 3 City flood reports in La Jolla, 1 news story. |
| 2026-12-02 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 6.8 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-12-02 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 6.8 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-12-02 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 6.8 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-12-01 | Rain: Pacific Beach | Moderate | Moderate | right | 2.16 in of rain at San Diego airport (heaviest 6 hours 1.06 in). 4 City flood reports in Pacific Beach, 2 news stories. |
| 2026-12-01 | Rain: Mission Beach | Moderate | Moderate | right | 2.16 in of rain at San Diego airport (heaviest 6 hours 1.06 in). 5 City flood reports in Mission Beach, 2 news stories. |
| 2026-12-01 | Rain: La Jolla | Moderate | Minor | close | 2.16 in of rain at San Diego airport (heaviest 6 hours 1.06 in). 1 City flood report in La Jolla, 1 news story. |
| 2026-12-01 | Coast: Pacific Beach | Low | Minor | close | Mission Bay peaked at 6.1 ft. 0 City flood reports in Pacific Beach on a high-tide day, 2 news stories. |
| 2026-12-01 | Coast: Mission Beach | Low | Minor | close | Mission Bay peaked at 6.1 ft. 0 City flood reports in Mission Beach on a high-tide day, 1 news story. |
| 2026-12-01 | Coast: Crown Point | Low | Minor | close | Mission Bay peaked at 6.1 ft. 0 City flood reports in Crown Point on a high-tide day, 2 news stories. |
| 2026-11-30 | Rain: Pacific Beach | Low | Minor | close | 0.36 in of rain at San Diego airport (heaviest 6 hours 0.25 in). 2 City flood reports in Pacific Beach, 2 news stories. |
| 2026-11-30 | Rain: Mission Beach | Low | Minor | close | 0.36 in of rain at San Diego airport (heaviest 6 hours 0.25 in). 1 City flood report in Mission Beach, 2 news stories. |
| 2026-11-30 | Rain: La Jolla | Low | Minor | close | 0.36 in of rain at San Diego airport (heaviest 6 hours 0.25 in). 1 City flood report in La Jolla. |
| 2026-11-30 | Coast: Pacific Beach | Low | Minor | close | Mission Bay peaked at 5.6 ft. 0 City flood reports in Pacific Beach on a high-tide day, 2 news stories. |
| 2026-11-30 | Coast: Mission Beach | Low | Minor | close | Mission Bay peaked at 5.6 ft. 0 City flood reports in Mission Beach on a high-tide day, 1 news story. |
| 2026-11-30 | Coast: Crown Point | Low | Minor | close | Mission Bay peaked at 5.6 ft. 0 City flood reports in Crown Point on a high-tide day, 2 news stories. |
| 2026-11-29 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 6.3 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-11-28 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.1 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-11-28 | Coast: Mission Beach | Moderate | No reports | unverified | Mission Bay peaked at 7.1 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-11-27 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 7.7 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-11-27 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 7.7 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-11-27 | Coast: Crown Point | Low | Minor | close | Mission Bay peaked at 7.7 ft. 1 City flood report in Crown Point on a high-tide day. |
| 2026-11-26 | Coast: Pacific Beach | Moderate | Minor | close | Mission Bay peaked at 8.1 ft. 1 City flood report in Pacific Beach on a high-tide day. |
| 2026-11-26 | Coast: Mission Beach | Major | Moderate | close | Mission Bay peaked at 8.1 ft. 3 City flood reports in Mission Beach on a high-tide day, 2 NWS storm reports. |
| 2026-11-26 | Coast: Crown Point | Minor | Minor | right | Mission Bay peaked at 8.1 ft. 1 City flood report in Crown Point on a high-tide day. |
| 2026-11-25 | Coast: Pacific Beach | Moderate | Minor | close | Mission Bay peaked at 8.3 ft. 2 City flood reports in Pacific Beach on a high-tide day, 3 news stories. |
| 2026-11-25 | Coast: Mission Beach | Moderate | Moderate | right | Mission Bay peaked at 8.3 ft. 5 City flood reports in Mission Beach on a high-tide day, 3 news stories. |
| 2026-11-25 | Coast: Crown Point | Minor | Minor | right | Mission Bay peaked at 8.3 ft. 0 City flood reports in Crown Point on a high-tide day, 3 news stories. |
| 2026-11-24 | Coast: Pacific Beach | Moderate | Minor | close | Mission Bay peaked at 8.2 ft. 1 City flood report in Pacific Beach on a high-tide day, 3 news stories. |
| 2026-11-24 | Coast: Mission Beach | Moderate | Moderate | right | Mission Bay peaked at 8.2 ft. 2 City flood reports in Mission Beach on a high-tide day, 2 NWS storm reports, 5 news stories. |
| 2026-11-24 | Coast: Crown Point | Minor | Minor | right | Mission Bay peaked at 8.2 ft. 0 City flood reports in Crown Point on a high-tide day, 3 news stories. |
| 2026-11-23 | Coast: Pacific Beach | Moderate | Minor | close | Mission Bay peaked at 8.0 ft. 1 City flood report in Pacific Beach on a high-tide day. |
| 2026-11-23 | Coast: Mission Beach | Moderate | Minor | close | Mission Bay peaked at 8.0 ft. 0 City flood reports in Mission Beach on a high-tide day, 2 news stories. |
| 2026-11-23 | Coast: Crown Point | Minor | No reports | unverified | Mission Bay peaked at 8.0 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-11-22 | Coast: Pacific Beach | Minor | Minor | right | Mission Bay peaked at 7.6 ft. 1 City flood report in Pacific Beach on a high-tide day, 1 news story. |
| 2026-11-22 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 7.6 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-11-22 | Coast: Crown Point | Low | Minor | close | Mission Bay peaked at 7.6 ft. 0 City flood reports in Crown Point on a high-tide day, 1 news story. |
| 2026-11-21 | Coast: Pacific Beach | Low | Minor | close | Mission Bay peaked at 7.0 ft. 0 City flood reports in Pacific Beach on a high-tide day, 1 news story. |
| 2026-11-21 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 7.0 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-11-21 | Coast: Crown Point | Low | Minor | close | Mission Bay peaked at 7.0 ft. 0 City flood reports in Crown Point on a high-tide day, 1 news story. |
| 2026-11-20 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 6.6 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-11-19 | Rain: Pacific Beach | Low | Low | right | 0.40 in of rain at San Diego airport (heaviest 6 hours 0.40 in). No flood reports from Pacific Beach to the City, NWS or local news. |
| 2026-11-19 | Rain: Mission Beach | Low | Minor | close | 0.40 in of rain at San Diego airport (heaviest 6 hours 0.40 in). 0 City flood reports in Mission Beach, 1 news story. |
| 2026-11-19 | Rain: La Jolla | Low | Low | right | 0.40 in of rain at San Diego airport (heaviest 6 hours 0.40 in). No flood reports from La Jolla to the City, NWS or local news. |
| 2026-11-19 | Coast: Mission Beach | Low | Minor | close | Mission Bay peaked at 6.1 ft. 0 City flood reports in Mission Beach on a high-tide day, 1 news story. |
| 2026-11-18 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 5.5 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-11-18 | Coast: Mission Beach | Low | Minor | close | Mission Bay peaked at 5.5 ft. 0 City flood reports in Mission Beach on a high-tide day, 1 news story. |
| 2026-11-18 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 5.5 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-11-17 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 5.3 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-11-17 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 5.3 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-11-17 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 5.3 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-11-16 | Rain: Pacific Beach | Low | Minor | close | 0.25 in of rain at San Diego airport (heaviest 6 hours 0.23 in). 2 City flood reports in Pacific Beach. |
| 2026-11-16 | Rain: Mission Beach | Low | Low | right | 0.25 in of rain at San Diego airport (heaviest 6 hours 0.23 in). No flood reports from Mission Beach to the City, NWS or local news. |
| 2026-11-16 | Rain: La Jolla | Low | Low | right | 0.25 in of rain at San Diego airport (heaviest 6 hours 0.23 in). No flood reports from La Jolla to the City, NWS or local news. |
| 2026-11-16 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 5.4 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-11-16 | Coast: Mission Beach | Low | No reports | unverified | Mission Bay peaked at 5.4 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-11-16 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 5.4 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-11-15 | Coast: Pacific Beach | Low | No reports | unverified | Mission Bay peaked at 5.9 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-11-15 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 5.9 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-11-15 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 5.9 ft. No flooding reported from Crown Point to the City, NWS or local news. |
| 2026-11-14 | Coast: Pacific Beach | Minor | No reports | unverified | Mission Bay peaked at 6.5 ft. No flooding reported from Pacific Beach to the City, NWS or local news. |
| 2026-11-14 | Coast: Mission Beach | Minor | No reports | unverified | Mission Bay peaked at 6.5 ft. No flooding reported from Mission Beach to the City, NWS or local news. |
| 2026-11-14 | Coast: Crown Point | Low | No reports | unverified | Mission Bay peaked at 6.5 ft. No flooding reported from Crown Point to the City, NWS or local news. |
