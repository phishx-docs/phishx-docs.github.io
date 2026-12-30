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

### Reports with different bodies

When the reports of one case do not have the same body the page says so: read each body before deciding.

## Tips and best practices

::: tip Tip
"No alert" in the link check is not "safe": it only says that no list knows the links.
:::

## See also

- [Phishing Assistant Results](/en/guide/console/results/results-assistant)
- [Results Dashboards](/en/guide/console/results/results-dashboards)
