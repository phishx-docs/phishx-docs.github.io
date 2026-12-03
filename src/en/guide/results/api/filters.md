---
layout: TableLayout-2-25_75
title: API Filters
tags:
  - Results
  - Dashboards
  - Indicators
  - Reports
  - Events
  - Export
  - API
---

# API Filters

::: tip Schedule a call with our specialists
To accelerate your internal integration with the PhishX API, schedule a call with our specialists to understand your needs and recommend the best reports and actions.
:::

How to filter results in the API.

| Filter    | Description                                                                                          |
| :-------- | :--------------------------------------------------------------------------------------------------- |
| report    | Report identifier. Default is **Simplified Report** (**report_simple_1**).                           |
| date      | Campaign date filter. Default is **1 full month** (**C30**).                                         |
| objective | Campaign objective. Can be **Simulation** (**simulation**) or **Communication** (**communication**). |
| category  | Campaign category. Can be **Official** (**official**) or **Validation** (**validation**).            |

## Report (report)

Other reports can be requested via the API.

| Identifier                       | Description                                                        |
| :------------------------------- | :----------------------------------------------------------------- |
| report_simple_1                  | Simplified report of actions by campaign and person.               |
| report_simple_1_pre              | Pre-processed simplified report of actions by campaign and person. |
| report_campaigns                 | Report with all campaigns.                                         |
| report_details_1                 | Detailed report of all accesses.                                   |
| report_all_stats                 | Statistical report with all actions of a person and campaign.      |
| report_multitenancy_isp_complete | Detailed filtered report of all accesses and ISPs.                 |

## Date (date)

| Identifier         | Description                                                                                              |
| :----------------- | :------------------------------------------------------------------------------------------------------- |
| 20240101\|20241231 | Campaign data from 01/01/2024 to 12/31/2024. Can be used with any date in the YYYYMMDD\|YYYYMMDD format. |
| A0                 | Current month                                                                                            |
| 30                 | 1 month                                                                                                  |
| L30                | Last month                                                                                               |
| C30                | 1 full month                                                                                             |
| 60                 | 2 months                                                                                                 |
| C60                | 2 full months                                                                                            |
| A90                | Current quarter                                                                                          |
| 90                 | 3 months                                                                                                 |
| C90                | 3 full months                                                                                            |
| L90                | Last quarter                                                                                             |
| 120                | 4 months                                                                                                 |
| C120               | 4 full months                                                                                            |
| A180               | Current semester                                                                                         |
| 180                | 6 months                                                                                                 |
| C180               | 6 full months                                                                                            |
| L180               | Last semester                                                                                            |
| A365               | Current year                                                                                             |
| 365                | 1 year                                                                                                   |
| C365               | 1 full year                                                                                              |
| L365               | Last year                                                                                                |
| 730                | 2 years                                                                                                  |
| C730               | 2 full years                                                                                             |
| 1095               | 3 years                                                                                                  |
| C1095              | 3 full years                                                                                             |
| 1825               | 4 years                                                                                                  |
| C1825              | 4 full years                                                                                             |
| 2190               | 5 years                                                                                                  |
| C2190              | 5 full years                                                                                             |
