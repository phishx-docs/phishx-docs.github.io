---
title: Registry
tags:
  - Requirements
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Registry

## Summary

1. **Update your Windows Registry** to load your local file.

## Settings

1. **Identify your Microsoft Office version** and adjust the entries to match your version.

   Optionally, if you have more than one version, create additional settings.

2. **Create a registry file** with the new settings.

   Optionally, change the local path of the Safe Senders List.

```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\Office\16.0\Outlook\Options\Mail]
"JunkMailImportLists"=dword:00000001
"JunkMailSafeSendersFile"="d:\\SafeSenders.txt"
```

![Registry](https://cdn.phishx.io/phishx-docs/images/phishx_settings_docs_safe_senders_list_02.jpg)

3. Set these settings as default and apply them to **all users**.

   Optionally, make sure you can update it to add or revoke any domains as needed.
