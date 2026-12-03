---
layout: TableLayout-2-25_75
title: Group Policy
tags:
  - Requirements
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Group Policy

## Summary

1. **Configure** and **deploy** a new Outlook policy.

## Settings

1. **Open** your **Group Policy**.

2. **Import** the Outlook template.

   Choose the user scope.

   ![Microsoft Outlook](https://cdn.phishx.io/phishx-docs/images/phishx_settings_docs_gpo_safe_senders_list_01.jpg)

3. **Configure** your new Outlook policy.

| Policy                                                                                         | Settings                                                                                                                                        |
| :--------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| Overwrite or append junk mail import list                                                      | Category: Junk E-mail<br>Path: Microsoft Outlook 2016\Outlook Options\Preferences\Junk E-mail<br>Settings: Not Configured (Default is append)   |
| Specify path to Safe Senders list                                                              | Category: Junk E-mail<br>Path: Microsoft Outlook 2016\Outlook Options\Preferences\Junk E-mail<br>Settings: Enabled (Your local Path)            |
| Trigger to apply junk email list settings                                                      | Category: Junk E-mail<br>Path: Microsoft Outlook 2016\Outlook Options\Preferences\Junk E-mail<br>Settings: Enabled                              |
| Automatically download content for email from people in Safe Senders and Safe Recipients Lists | Category: Automatic Picture Download Settings<br>Path: Microsoft Outlook 2016\Security\Automatic Picture Download Settings<br>Settings: Enabled |

<br>

4. **Test** your policy and **deploy** it in your environment.
