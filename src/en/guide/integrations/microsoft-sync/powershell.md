---
title: Microsoft Sync - PowerShell
tags:
  - Integrations
  - Microsoft
  - Azure
  - AD
  - 365
---

# Microsoft Contact Sync - PowerShell

::: tip You can download or copy the scripts
For convenience, you can download the scripts at [PowerShell Scripts](https://cdn.phishx.io/phishx-docs/microsoft_sync.zip), or copy the commands and run them through similar files inside your environment.
:::

## Settings

0. **Download the Scripts** from the file: [PowerShell Scripts](https://cdn.phishx.io/phishx-docs/microsoft_sync.zip)

1. **Configure your information** in the **settings.json** file.

   Change your subdomain and your main domain.

<br>

```
{
"TenantJSONFile": "tenant.json",
"APPJSONFile": "app.json",
"MAINDOMAIN": "mydomain.com",
"SECRETJSONfile": "appsecret.json",
"PhishXSubdomain": "myphishxsubdomain",
"appName": "PhishX-Contacts-Integration-PS-2026",
"appKey": "PhishX-Contacts-Integration-PS-2026",
"appHomePageUrl": "https://www.phishx.io/"
}
```

2. Open **Windows PowerShell** as a local administrator.

   Allow **local scripts in the session**.

```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```

![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_401.png)

Run the **installation script**.

```powershell
.\install.ps1
```

NOTE: Installing local modules may take a while.

![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_402.png)

3. Grant **consent** through the generated link.

   Access the link: **Admin Consent URL**

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_403.png)

   Access the link and click **Accept**.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_008.png)

4. View the **settings**.

   Access the link: **Admin Console URL**

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_403.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_102.png)
