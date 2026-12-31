---
title: "Directory Sync (Microsoft & Google)"
tags:
  - Directory Sync
  - Microsoft Entra ID
  - Google Workspace
---

# Directory Sync (Microsoft & Google)

> Connect Microsoft Entra ID or Google Workspace to keep employees, groups, and departments automatically synchronized.

## What this page does

**People › Sync** supports **Microsoft** and **Google** directories with group filtering, attribute mapping, and run status visibility.

## Video: primary task step by step

::: tip Step-by-step walkthrough: Configure Microsoft or Google directory sync
The final step-by-step walkthrough video for this screen will be published in Phase 7 (by Jan 15, 2027).
:::

## Primary task: Configure Microsoft or Google directory sync

1. Select **Microsoft** or **Google** under **People › Sync**.
2. Click **Edit**, complete consent/credentials, choose synced groups/OUs, and map attributes.
3. Save and verify sync status on the overview screen.

## Secondary tasks

### Troubleshoot sync warnings

Review skipped accounts in [People Errors](/en/guide/console/people/people-errors).

### Read the sync state and history

The page shows the **sync state** in words (up to date, failing, expiring, disconnected), the last and the next run and the **history** of the runs, without asking Microsoft or Google when it opens. When something is wrong, the **What to do** block explains the cause and offers the action that solves it; a run that failed opens its explanation in a side panel. **Verify** asks the provider now and stores the answer in the state.

### Confirm a refused removal

A sync that would remove a large share of the people is **refused** and nothing is written. Check the numbers: if the removal is expected, use **Confirm removal** (it needs write permission; the confirmation is recorded in the audit log and counts for that read of the directory only). If it is not, correct the groups and domains in **Edit**.

## Tips and best practices

::: tip Tip
Syncing department, title, and manager unlocks rich dashboard segmentation.
:::

## See also

- [People Lists & Contact Import](/en/guide/console/people/people-lists)
- [People Teams](/en/guide/console/people/people-teams)
- [People & Import Errors](/en/guide/console/people/people-errors)
