---
title: Microsoft Sync - Helper
tags:
  - Integrations
  - Microsoft
  - Azure
  - AD
  - 365
---

## Settings

1. Access **Azure Active Directory** at: [Azure Active Directory](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview).

   Access **Overview**.

   ![Azure Active Directory](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_helper_000.png)

   Copy **Tenant Name**, **Tenant ID**, and **Primary domain**.

   ```
   Tenant Name: phishxmsdev
   Tenant ID: bcb53ee9-0c7c-4768-86ea-...
   Primary domain: phishxmsdev.onmicrosoft.com
   ```

2. Access **App registrations**. Choose your **application** at: [App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).

   Access **Overview**.

   ![App registrations](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_helper_001.png)

   Copy **Client ID** and **Object ID**.

   ```
   Application (client) ID: 63c62ddc-8a44-45f2-8ec9-...
   Object ID: a0a3cc0f-5351-4a38-892e-...
   ```

   Access **Certificates & secrets**.

   ![Certificates & secrets](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_helper_002.png)

   Copy the secret **Value**.

   NOTE: If you cannot copy it, you can create a new secret.

   ```
   Secret Value: Rt78Q~d3bwAdgiOJUPYFeFRv_...
   ```

3. Access the **PhishX Consent Helper** at: [PhishX Consent Helper](https://phishx.phishx.io/live/en/microsoftgraph/helper).

   ![PhishX Consent Helper](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_helper_010.png)

   Enter your PhishX **subdomain**. Your subdomain is usually the main domain of your website.

   ```
   Site: www.phishx.io
   Subdomain: phishx
   ```

   **Enter the copied data** into the respective fields.

   Click **Generate**.

   ![PhishX Consent Helper](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_helper_011.png)

   Copy the consent URL in **URL** and access it.

   ![PhishX Consent Helper](https://cdn.phishx.io/phishx-docs/phishx_auth_001.png)

   Grant consent.

   Copy the status URL in **Status** and access it.

   Verify that the status is complete. The status should look similar to the following image:

   ![PhishX Consent Helper](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_102.png)

4. **Request support from the PhishX team** or **continue configuring** your **PhishX Environment** in: [PhishX Settings](settings_phishx/).
