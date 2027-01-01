---
title: "Reported E-mails"
tags:
  - Reported E-mails
  - Triage
  - SOC
---

# Reported E-mails

> The queue of the e-mails people reported with the Outlook and Gmail button, one case per message.

## What this page does

**Reported E-mails** is the queue of what people reported with the PhishX button in Outlook and Gmail. Reports of the same message are one **case**. Nothing is answered by itself, and nothing of a reported e-mail is loaded, run or followed by the page.

## Video: primary task step by step

::: tip Step-by-step walkthrough: Read a reported e-mail safely
The final step-by-step walkthrough video for this screen will be published in Phase 7 (by Jan 15, 2027).
:::

## Primary task: Read a reported e-mail safely

1. Open **Queue**: the cases that wait, the longest in the queue first.
2. Open a case by its subject.
3. Read **Link check**: a hint about the links of the message, with the level of each hostname and domain.
4. Read **Message**: only the text. The destinations are written so that they cannot be clicked (`hxxp`, `[.]`).
5. Open **Original look** only if you need the layout: the server writes the message again without scripts, forms or working links.

## Secondary tasks

### Views

**Queue** holds the new cases and the ones under analysis. **Malicious**, **Spam**, **Safe** and **Archived** hold the closed ones, **All** every case. **Simulations** lists the PhishX simulations people reported: they count in their campaign and never enter the queue.

### Filters

Filter by subject, link check level and period. **More filters** adds the sender, who reported, the reporter's domain, attachments and "PhishX by its headers".

### Take, decide and reopen

Who may change things (the administration profiles) has, on a case:

- **Take**: the case is under analysis with you. Somebody else can take it over later, and the history keeps who had it. It is also in the menu of each row of the queue.
- **Verdict** and **Close the case**: choose **Malicious**, **Spam** or **Safe**, and write a comment for the team if you want. Switch **Tell who reported** on or off (and, when changing a verdict already sent, **Send a correction**). Use **Preview answer** to check the message before closing: each enabled person of the company gets the answer in their language, with no links or pieces of the reported e-mail, `Reply-To` set to the company's report address, and your company's optional closing note.
- **Keep “verdict”**: when a closed case is reported again it comes back to the queue, and the earlier verdict is not applied by itself. Check that it is the same message; the page asks before it keeps the verdict and lets you tell only the people who reported later.
- **Reopen**: a closed or archived case is under analysis with you again.

If somebody else changes the case while you look at it, your action is not applied: the page says who changed it and shows the case as it is. Everything is in the **History**, with who and when.

### Create a simulation template draft from a case

Writers can click **Create simulation template** on any case to open [Templates › Company](/en/guide/console/templates/templates-editor-and-ai) pre-filled with a sanitized HTML draft: every link is rewritten to `%link%`, the objective is set to **Simulation**, nothing is saved until you confirm, and it works even when AI is disabled.

### Reports with different bodies

When the reports of one case do not have the same body the page says so: read each body before deciding.

### Queue measures, Triage Dashboard, and SIEM API

At the top of the queue, four figures show how many cases are waiting, how long the oldest has waited, and the median time to first look and verdict for the filtered period. Open **See the numbers** or the [Triage Dashboard](/en/guide/console/results/results-dashboards-triage) for 12-month history, p90 verdict times, top-20 reporters, and zero-PII `.xlsx` exports. For SIEM pipelines, `GET /api/v1/company/events/reports` includes each report's `triage` summary.

### Bulk actions, similar cases, merge and split

- **Bulk actions**: select up to 100 cases in the queue to **Take**, **Mark as**, **Keep verdict**, or **Merge**. Every action asks first and skips cases changed by someone else; re-reported cases and cases with differing bodies are never decided in bulk.
- **Similar and merge**: on a case, **Similar** lists other open cases with the same sender and subject or sharing a critical hostname. Merging moves reports into the earliest case and stays in history.
- **Split out**: on a multi-report case, the **Split out** button splits a report into its own new case in the queue.

### Forwarding and tenant custom answer paragraph

In [Settings › Company Profile](/en/guide/console/settings/settings-company-profile), the **Send e-mail to the security team on every report** switch (on by default) lets you turn off report forwarding when working solely from the queue, and the optional **custom answer paragraph** (plain text up to 500 chars, no links) appends a standard closing note to every verdict and correction email sent to reporters.

## Tips and best practices

::: tip Tip
"No alert" in the link check is not "safe": it only says that no list knows the links.
:::

## See also

- [Triage Dashboard (Reported E-mails)](/en/guide/console/results/results-dashboards-triage)
- [Phishing Assistant Results](/en/guide/console/results/results-assistant)
- [Results Dashboards](/en/guide/console/results/results-dashboards)
- [Create & edit templates with the AI Assistant](/en/guide/console/templates/templates-editor-and-ai)
