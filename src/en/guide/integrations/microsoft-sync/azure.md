---
title: Microsoft Sync - Azure
tags:
  - Integrations
  - Microsoft
  - Azure
  - AD
  - 365
---

# Microsoft Contact Sync - Azure

::: tip Simplified configuration via PowerShell
App registration settings are easier to configure using PowerShell commands.
:::

## Settings

1. **Register a new application** at: [App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).

   Click **New registration**.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_201.png)

2. Configure the new application.

   In **Name**, enter: **PhishX - Azure Contacts Integration - 2026**

   Under **Supported account types**, choose according to your organization: **Accounts in this organizational directory only (phishxmsdev only - Single tenant)**

   Under **Redirect URI (optional)**, choose the **Web** type and enter the URL with your subdomain: **https://{subdomain}.phishx.io/live/en/microsoftgraph**

   NOTE: Your PhishX **subdomain** is usually the main domain of your website. Check with our support to confirm.

   ```
   Site: www.phishx.io
   Subdomain: phishx
   ```

   Click **Register**.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_202.png)

3. Access **API permissions**.

   Check the default delegated permissions.

   Delegated permissions.

   ```
   User.Read
   ```

   Click **Add a permission**.

   Select **Microsoft Graph**.

   Select **Application permissions**.

   Add the following permissions.

   Application permissions.

   ```
   User.Read.All
   Group.Read.All
   Application.Read.All
   ```

   Click **Add a permission**.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_203.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_204.png)

   Your final permissions should be:

   ```
   User.Read
   User.Read.All
   Group.Read.All
   Application.Read.All
   ```

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_205.png)

4. Access **Certificates & secrets**.

   Click **Client Secrets**.

   Click **New Client Secret**.

   In **Description**, enter: **PhishX-Azure-Contacts-2026**

   Under **Expires**, select **730 days (24 months)**.

   Click **Add**.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_206.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_207.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_208.png)

   Copy the secret **Value**.

   ```
   **Secret Value**: Rt78Q~d3bwAdgiOJUPYFeFRv_...
   ```

5. **Build your consent URL** in: [PhishX Consent Helper](helper/).
