---
title: Sync state and alerts
tags:
  - Integrations
  - Microsoft
  - Google
  - Sync
---

# Sync state and alerts

PhishX reads your company's directory (**Microsoft Entra ID** or **Google Workspace**) on Saturdays, at the frequency you chose, and updates the imported lists. This page explains what each state and each alert means and what to do.

The state, the last and the next run and the history are in **People** and **Sync**, under **Microsoft** or **Google**.

## What each state means

| State            | What it means                                                              | What to do                                                                                               |
| :--------------- | :------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------- |
| **Up to date**   | The last sync was completed.                                               | Nothing.                                                                                                 |
| **Expiring**     | The secret of the Microsoft application expires within 30 days.            | [Renew the secret](#renew-the-secret-of-the-microsoft-application).                                      |
| **Expired**      | The secret of the Microsoft application expired. Microsoft refuses access. | [Renew the secret](#renew-the-secret-of-the-microsoft-application).                                      |
| **Disconnected** | Microsoft or Google refused the access granted to PhishX.                  | [Connect again](#connect-again).                                                                         |
| **Failing**      | The last sync was not completed, or would remove too many people.          | Read **What to do** on the page. If it is a removal, [check and confirm it](#confirm-a-removal).         |
| **Overdue**      | The due date is past and the sync did not run.                             | Click **Actions** and **Verify**. If it goes on, write to [support@phishx.io](mailto:support@phishx.io). |
| **Never run**    | The directory is connected and was not synced yet.                         | Click **Actions** and **Import**, or wait for the next Saturday.                                         |

When a sync fails, the imported lists stay as they were at the last completed sync: people who joined the company since then are not in them, and people who left still are.

## The e-mail alerts

::: tip Gradual activation
PhishX switches the alerts on little by little. While they are not on in your environment, follow the state on the sync page.
:::

| Alert                            | When it is sent                                                                         | What to do                                                          |
| :------------------------------- | :-------------------------------------------------------------------------------------- | :------------------------------------------------------------------ |
| **The secret expires in … days** | 30, 14, 7 and 1 days before the date, and on the day it expired.                        | [Renew the secret](#renew-the-secret-of-the-microsoft-application). |
| **The sync failed**              | When a scheduled sync fails for a reason the company can solve. Repeated after 4 weeks. | Follow **What to do** in the e-mail.                                |
| **The sync would remove …**      | When a sync was refused because it would remove too many people.                        | [Check and confirm](#confirm-a-removal).                            |
| **The sync works again**         | At the first completed sync after an alert.                                             | Nothing.                                                            |

To choose who receives them, go to **People** and **Sync**, click **Actions** and **Edit** and fill in **Alerts**:

- **Send alerts**: off, nobody is e-mailed; the page still shows the state.
- **Alert addresses**: addresses separated by commas. Empty, the alerts go to the administrators of the company in PhishX.

## Renew the secret of the Microsoft application

1. Open **App registrations** and choose the **application** connected to PhishX: [App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).

2. Open **Certificates & secrets**, click **New client secret** and choose how long it is valid.

3. Copy the **Value** of the new secret.

   NOTE: Microsoft shows the **Value** only once. The **Secret ID** does not work.

4. Open the **PhishX Consent Helper** and enter the same data as in the first connection, with the new secret. The steps are in [Microsoft Sync - Helper](../microsoft-sync/helper/).

5. Grant the **consent** with a Microsoft administrator.

6. In PhishX, go to **People**, **Sync** and **Microsoft**. Click **Actions** and **Verify**: the state and the new expiry date are updated.

7. (Optional) Click **Actions** and **Import** instead of waiting for the next Saturday.

After that, the old secret can be removed from the application.

## Connect again

- **Microsoft**: go through the [Helper](../microsoft-sync/helper/) again. It ends with the consent of a Microsoft administrator.
- **Google**: go to **People**, **Sync** and **Google**, click **Actions** and **Authenticate** with an administrator account of Google Workspace. The steps are in [Google Sync - Settings](../google-sync/settings/).

## Confirm a removal

A sync that would remove more than 30% of the imported people is refused, in directories of 20 people or more. Nothing is written: nobody is removed or added until an administrator decides.

1. Go to **People** and **Sync**, under **Microsoft** or **Google**.

2. Check the numbers: how many people there were and how many would be removed.

3. If the removal **is expected** (a group or a domain left the choice, the licence filter changed), click **Confirm removal**.

   If the removal **is not expected**, click **Actions** and **Edit** and correct the domains and groups. The next sync reads the directory again.

The confirmation needs write permission, counts for that read of the directory only and is recorded in the audit log with your user. If the directory is read again and the numbers change, the removal is refused again.
