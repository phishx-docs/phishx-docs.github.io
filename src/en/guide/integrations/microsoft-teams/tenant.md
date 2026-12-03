---
title: Microsoft Teams - Tenant
tags:
  - Integrations
  - Microsoft
  - Teams
---

# Microsoft Teams - Tenant

::: tip Administrative account
To modify Tenant settings and register a new application, you need to use an administrative account.
:::

## Settings

1. Access the **Azure Portal** at: [Azure Portal](https://portal.azure.com/).

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_001.png)

2. Access **Tenant Properties** at: [Tenant Properties](https://portal.azure.com/#view/Microsoft_AAD_IAM/TenantProperties.ReactView).

   Copy the **Tenant Name**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_002.png)

3. Access **App registrations** at: [App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_003.png)

   Go to **All applications**.

   Create a new one in **New registration**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_004.png)

   **Name**: PhishX-Teams

   **Who can use this application or access this API?**: Accounts in this organizational directory only (... only - Single tenant)

   **Redirect URI (optional)**: Web - https://{subdomain}.phishx.io/live/api/v1/msteams

   Click **Register**.

4. Go to **Certificates & secrets** and **Client secrets**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_006.png)

   Create a new one in **New client secret**.

   **Description**: PhishX-Teams-2024

   **Expires**: 730 days (24 months)

   Click **Add**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_007.png)

   Copy the **Client Secret Value**.

   Copy the **Secret Expiration Date**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_006.png)

5. Go to **API permissions**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_008.png)

   Add the Microsoft Graph application permissions in **Add a permission**.

   ChannelMember.Read.All

   Group.Read.All

   TeamMember.Read.All

   User.ReadBasic.All

   Grant admin consent in **Grant admin consent for ...**.

6. Go to **Overview**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_009.png)

   Copy the **Client ID** from **Application (client) ID**.

   Copy the **Tenant ID** from **Directory (tenant) ID**.

7. Access the **PhishX Platform**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_101.png)

   Go to **Integrations**, **Microsoft Teams**, and **Environments**.

   Click **Actions** and **Edit**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_102.png)

   Enter the data copied from Azure.

   **Tenant Name**
   **Client Secret Value**
   **Secret Expiration Date**
   **Client ID**
   **Tenant ID**

   Define which **domains** will be allowed.

   Click **Update**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_103.png)
