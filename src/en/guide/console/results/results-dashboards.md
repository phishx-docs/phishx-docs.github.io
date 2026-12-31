---
title: "Results Dashboards"
tags:
  - Results
  - Dashboards
  - KPIs
---

# Results Dashboards

> Analyze simulation, training, certification, evolution, business group, and risk metrics across 17 interactive dashboard views with filters and drill-down.

## What this page does

**Dashboards** is the analytics hub of PhishX, consolidating delivery, open, click, credential submission, phishing report, and training completion rates across 17 views (`?view=`).

## Video: primary task step by step

::: tip Step-by-step walkthrough: Filter KPIs and inspect drill-down details
The final step-by-step walkthrough video for this screen will be published in Phase 7 (by Jan 15, 2027).
:::

## Primary task: Filter KPIs and inspect drill-down details

1. Pick a view under **Dashboards** in the side menu (such as **Main**, **Simplified**, **Certification**, **Evolution**, or **Security**).
2. Open **Filters** to narrow results by date range, campaign, department, team, or tags.
3. Click any chart bar, slice, or KPI card to open the **drill-down** table of underlying events.
4. Use the chart menu to export visual assets or tabular data.

## Secondary tasks

### Explore all 17 dashboard views

Switch between **Main**, **Custom**, **Simplified**, **Business Group** (multi-tenant processed indicators across your company group or partner tenants, filtered by date, objective, and category and grouped by subdomain or domain), **Certification**, **Cycle**, **Person**, **Gamification**, **Benchmarking**, **Evolution**, **Delivery**, **Chart Timeline**, **Answers**, **Devices**, **Locations**, **Security**, and **Human Risk**.

### Read the Human Risk view

**Human Risk** shows how much risk each group carries, from 0 to 100: the higher, the more risk. Only official simulations delivered to the person count, and recent ones weigh more.

1. Read the tiles: people rated, share at the **medium level or above**, average score, trainings finished and the change since the last weekly record.
2. Under **Levels by group**, choose **Department**, **Manager** or **Domain**. Open **Numbers of each group** for the same data as a table.
3. Open **How it is calculated** for the rules and the limits of each level.
4. Use **Actions › Export the totals by group (.xlsx)** for a file without any person in it.

This view has no date or campaign filter: the score is today's. No person is shown. The levels of a group appear from 5 rated people on, and a group is added to **Remaining groups** when, compared with a group of another grouping, it would show the numbers of fewer than 5 people. A company admin turns the score on or off under **Settings › Company profile**; while it is off, nothing is calculated, and what was stored is removed at the next update of the results.

### Export charts and drill-down tables

Export individual charts via each widget's menu, or inspect and export detailed rows inside the drill-down modal.

### Visually customize any dashboard and save to your account

Click **Customize dashboard** in the header of any analytical dashboard view (`Main`, `Simplified`, `Certification`, `Cycle`, `Evolution`, `Delivery`, `Details`, `Timeline`, `Answers`, `Recurrence`, `Devices`, `Locations`, `Security`, `Gamification`, or `Benchmarking`) to enter visual edit mode:

1. **Add cross-dashboard KPIs (up to 10 items):** Open **Add KPI** to combine indicators from multiple dashboard types and saved **Custom KPIs** on one board.
2. **Reorder, resize, or remove:** Drag any card by its edit header strip or 6-dot grip handle (or use the `←` / `→` buttons and `Space` + arrow keys), toggle half/full width, or remove cards.
3. **Automatic weight check & processed data:** The editor verifies the query and render weight of your board and enables **Processed data** by default to keep multi-source boards fast.
4. **Save or restore default:** Click **Save to my account** so your customized layout loads automatically on future visits, or choose **Restore traditional dashboard** at any time to return to the built-in layout.

### Share Company, Role, and Partner Presets & Schedule Executive Board Digests

1. **Browse and apply shared presets:** Click **Presets** in the header to browse weight-verified layouts shared for your company, by your Partner/MSSP, or globally by PhishX. Click **Apply to my account** or **Clone in editor** to customize your own copy. Your personal account layout always takes priority over a company default preset, and you can switch to the unmodified built-in view anytime via **View traditional dashboard**.
2. **Publish a preset (`account_super`, Partner, or Management admins):** From visual edit mode, click **Publish as preset** to share your board across the company (or across child tenants as a Partner preset), optionally targeting specific console roles or setting it as the default board for users without a personal customization.
3. **Schedule recurring Executive Board Digests:** Open **Actions › Scheduled digests** to send a weekly or monthly inline KPI summary and A4 PDF Board Snapshot automatically to up to 25 verified recipients in their chosen language and timezone.

### Full Drill-Down & Pivot Chart Coverage (`Delivery`, `Main`, `Evolution`)

Click any tile or rate bar—including **Delivery** (`Entregas` sent, delivered, bounce reasons, and statuses), the first headline tile of **Main** (*Contacts sent*), and **Evolution** overall/focused-period totals and group bars (while period bars continue switching the focused period)—to inspect up to 50,000 underlying records and slice them in the interactive ECharts Pivot Chart.

### Set the default landing dashboard

Company admins can choose the default dashboard view under **Settings › Company Profile**.

## Tips and best practices

::: tip Tip
Press `Ctrl+K` and type any view name (e.g., *Benchmarking* or *Security*) to jump straight to it.
:::

## See also

- [Campaign Events](/en/guide/console/results/results-events)
- [Reports and Exports](/en/guide/console/results/results-reports)
- [Custom Dashboards](/en/guide/console/results/results-custom-dashboard)
