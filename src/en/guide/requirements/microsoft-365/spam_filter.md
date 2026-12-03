---
title: Spam filter
tags:
  - Requirements
  - Microsoft
  - Office
  - 365
---

# Spam filter

## Summary

1. Create a new Spam Filter under **protection** -> **spam filter**. Add our current list of domains: [Domains](../domains.html#separated-by-semicolons)

## Settings

1. Access the current **Microsoft 365 Exchange admin center**.

   [Exchange Admin Center](https://outlook.office365.com/ecp/)

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_365_10.webp)

2. Go to **spam filter** in the menu: **protection** -> **spam filter**.

   Add a new one. Click **+**.

   [Reference](https://docs.microsoft.com/en-us/microsoft-365/security/office-365-security/configure-your-spam-filter-policies)

   ![New Connector](https://cdn.phishx.io/phishx-docs/images/microsoft_365_11.webp)

3. Under **new spam filter policy** -> **\*Name**, enter "PhishX".

   ![Name](https://cdn.phishx.io/phishx-docs/images/microsoft_365_12.webp)

4. Under **new spam filter policy** -> **Domain allow list** -> **Always deliver email from the following domains to the inbox**.

   Click **+**.

5. Under **add allowed domain**, add our current list of domains: [Domains](../domains.html#separated-by-semicolons).

   Click **OK**.

   ::: tip Tip
   Remove all extra spaces after pasting.
   :::

   ![add allowed domain](https://cdn.phishx.io/phishx-docs/images/microsoft_365_13.webp)

   ![add allowed domain](https://cdn.phishx.io/phishx-docs/images/microsoft_365_14.webp)

6. In **new spam filter policy** -> **Apply to**, select **The recipient domain is** and add your own domains.

   Click **OK**.

   ![Apply to](https://cdn.phishx.io/phishx-docs/images/microsoft_365_15.webp)

   ![Apply to](https://cdn.phishx.io/phishx-docs/images/microsoft_365_16.webp)

7. Click **Save**.

   ![Update complete](https://cdn.phishx.io/phishx-docs/images/microsoft_365_17.webp)

   ![Information](https://cdn.phishx.io/phishx-docs/images/microsoft_365_18.webp)

   ![Connector created](https://cdn.phishx.io/phishx-docs/images/microsoft_365_19.webp)

   ![spam filter](https://cdn.phishx.io/phishx-docs/images/microsoft_365_20.webp)
