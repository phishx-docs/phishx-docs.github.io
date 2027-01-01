---
title: "Human Risk Dashboard"
tags:
  - Human Risk
  - Dashboards
  - Privacy
  - KPI API
---

# Human Risk Dashboard

> Track human risk scores (0 to 100) by Department, Manager, or Domain, inspect individuals with mandatory auditing, export group totals, and launch risk-level remediation campaigns.

## What this page does

**Results › Dashboards › Human Risk** shows how much risk each group carries today on a 0–100 scale (higher means greater risk). Only official simulations delivered to the person count, with recent events weighing more, and group privacy enforced at a minimum of 5 rated people.

## Video: primary task step by step

::: tip Step-by-step walkthrough: Analyze risk levels by group and export totals
The final step-by-step walkthrough video for this screen will be published in Phase 7 (by Jan 15, 2027).
:::

## Primary task: Analyze risk levels by group and export totals

1. Review the headline tiles: rated people, share at **medium level or above**, average score, trainings finished, and change since the last weekly snapshot.
2. Under **Levels by group**, switch between **Department**, **Manager**, or **Domain**, and open **Numbers of each group** for the tabular breakdown.
3. Open **How it is calculated** to review weighting rules and level thresholds.
4. Use **Actions › Export the totals by group (.xlsx)** to download every grouping with zero individual scores (manager rows include manager name or email).

## Secondary tasks

### Inspect people in a level and the Person Risk card

By default the dashboard shows groups only. When a company admin enables **Show the score of each person** under [Company Profile](/en/guide/console/settings/settings-company-profile), users with dashboard-details permission can:

1. Click a level (company list, chart bar, or table number) to open the side sheet of people ordered from highest to lowest score (**Not rated** opens no list).
2. Click **Export these people (.xlsx)** (up to 50,000 rows, requires `:export_reports`).
3. Click any person to open **Dashboards › Person** with the **Risk** card showing score breakdown and contributing simulations with weight and severity.

Every lookup and export writes an audit record first; if the audit write fails, the score is withheld.

### Send targeted campaigns to a risk level

Use a **Risk level** [Results List](/en/guide/console/people/people-results) (**Medium risk and above** and **High risk and above** are created automatically the first time per-person view is enabled). Membership is evaluated fresh at dispatch time and emptied immediately if per-person visibility is turned off.

### Privacy rules, KPI API, and My PhishX

- **Privacy (k ≥ 5):** group levels appear once at least 5 people are rated; any group that would expose fewer than 5 people across groupings is folded into **Remaining groups**.
- **KPI API:** `GET /api/v1/kpi/human_risk_1` (requires `:export_reports`) returns company, group totals, and weekly trend only—never individuals.
- **My PhishX:** in [Company Profile](/en/guide/console/settings/settings-company-profile), the separate opt-in switch **Show each person their own score in My PhishX** (off by default) lets employees view only their own level and reasons without campaign names or listing simulations from the last 30 days.

## Tips and best practices

::: tip Tip
This view intentionally has no date or campaign filter: it always reflects today's live human risk posture.
:::

## See also

- [Results Dashboards](/en/guide/console/results/results-dashboards)
- [Results Lists](/en/guide/console/people/people-results)
- [Executive Human Reports](/en/guide/console/results/results-human-reports)
- [Company Profile](/en/guide/console/settings/settings-company-profile)
