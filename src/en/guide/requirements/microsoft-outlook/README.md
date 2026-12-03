---
layout: TableLayout-2-25_75
title: Microsoft Outlook
tags:
  - Requirements
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Microsoft Outlook

::: tip Messages in your inbox
Email addresses and domain names on the Safe Senders List are never treated as junk email, regardless of the content of the message. You can add your contacts and other correspondents to the Safe Senders list to confirm you will always receive their messages in your inbox.
:::

::: tip Download images and content automatically
By default, Outlook does not download images or other content automatically, except when external content comes from a website in the Trusted Sites zone or from an address or domain specified on the Safe Senders List.
:::

## Summary

1. Add our domains to your **Safe Senders List**. [Domains](../domains.html#safe-senders-list)

2. Add any extra internal domains to your **Safe Senders List**.

## Settings

1. **Talk to your internal team** and **choose the best way** to configure your **Safe Senders List**.

   [Administrative Template files](https://www.microsoft.com/en-us/download/details.aspx?id=49030)

   [Office Customization Tool](https://docs.microsoft.com/en-us/deployoffice/oct/oct-2016-help-overview)

| Method                             | Description                                                                           |
| :--------------------------------- | :------------------------------------------------------------------------------------ |
| [Personal](personal/)              | Each person has to individually trust the sender and/or domain.                       |
| [List](list/)                      | You need to make an updated list available.                                           |
| [Registry](registry/)              | You need to change some settings in the Windows Registry.                             |
| [PowerShell](powershell/)          | You dynamically change some settings in the Windows Registry via PowerShell.          |
| Logon Script                       | Create an automated way to update a local file and change the Registry at each logon. |
| [Group Policy](gpo/)               | Use an official administrative template to deploy.                                    |
| [Exchange Online Protection](eop/) | Use Exchange Online Protection to deploy.                                             |

<br>

2. **Check your current** **Safe Senders** list in Microsoft Outlook.

   Access **Home** -> **Junk** -> **Junk E-mail Options** -> **Safe Senders**.

   ![Microsoft Outlook](https://cdn.phishx.io/phishx-docs/images/phishx_settings_docs_safe_senders_list_03.jpg)
