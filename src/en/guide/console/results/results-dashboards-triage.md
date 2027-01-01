---
title: "Triage Dashboard (Reported E-mails)"
tags:
  - Triage
  - Reported E-mails
  - Dashboards
  - SOC
---

# Triage Dashboard (Reported E-mails)

> Monitor reported-email volume, p90 verdict times, 12-month history, top-20 reporters, link-check agreement, and zero-PII aggregate Excel exports.

## What this page does

**Results › Dashboards › Triage** delivers consolidated analytics for the [Reported E-mails](/en/guide/console/results/results-triage) queue, helping security teams track incoming threat volume, response speed, and verdict alignment across a 12-month window.

## Video: primary task step by step

::: tip Step-by-step walkthrough: Analyze triage performance and export aggregates
The final step-by-step walkthrough video for this screen will be published in Phase 7 (by Jan 15, 2027).
:::

## Primary task: Analyze triage performance and export aggregates

1. Pick a time window using the period switcher (**7d**, **30d**, **90d**, or **All**) or click **Refresh** to reload current metrics.
2. Inspect the top summary tiles: total cases, open cases, **Malicious**, **Spam**, **Safe**, and **p90 verdict time**.
3. Review the **12-month history** table, **top-20 reporters**, and **link-check vs. verdict agreement**.
4. Click **Export (.xlsx)** (requires `:export_reports`) to download zero-PII aggregate totals, or jump straight to the queue in [Reported E-mails](/en/guide/console/results/results-triage).

## Secondary tasks

### Jump directly to queue operations

Use the direct queue link to open [Reported E-mails](/en/guide/console/results/results-triage), take open cases, run bulk actions, merge duplicates, or create a simulation template draft from a real reported message.

### Zero-PII spreadsheet export and SIEM API

The dashboard `.xlsx` export contains aggregate counts and historical trends only—no reporter PII. For SIEM pipelines, `GET /api/v1/company/events/reports` enriches report events with their `triage` case summary.

## Tips and best practices

::: tip Tip
Compare 7d vs. 90d p90 verdict time to verify SLA improvements as your team adopts bulk triage actions.
:::

## See also

- [Reported E-mails](/en/guide/console/results/results-triage)
- [Results Dashboards](/en/guide/console/results/results-dashboards)
- [Phishing Assistant Results](/en/guide/console/results/results-assistant)
- [Company Profile](/en/guide/console/settings/settings-company-profile)
