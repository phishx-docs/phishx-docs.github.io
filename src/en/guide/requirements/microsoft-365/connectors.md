---
title: Connectors
tags:
  - Requirements
  - Microsoft
  - Office
  - 365
---

# Connectors

::: tip Direct Sending
Sending via Connectors is optional for when it is not possible to configure the traditional security layers with our IPs and Domains in their respective allow lists. Some features may not work properly due to limitations of direct sending via Connectors.
:::

## Summary

1. Create a New Connector under **Mail flow** -> **Connectors**. Add our current list of Domains: [Domains](../domains.html#separated-by-lines)

## Settings

1. Access the new **Microsoft 365 Exchange admin center**.

   [Exchange Admin Center](https://admin.exchange.microsoft.com/#/homepage)

2. Go to **Connectors** in the menu: **Mail flow** -> **Connectors**.

   [Reference](https://docs.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/use-connectors-to-configure-mail-flow)

   Click **Add a connector**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_001.png)

3. Under **New connector** -> **Connection from**, select **Partner organization**.

   Click **Next**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_002.png)

4. Under **Connector name** -> **Name**, enter "PhishX" and select **Turn it on**.

   Click **Next**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_003.png)

5. Under **Authenticating sent email**, select **By verifying that the sender domain matches one of the following domains**. Add our list of Domains: [Domains](../domains.html#separated-by-lines).

   **Recommended:** select instead **By verifying that the IP address of the sending server matches** and add `34.95.160.116`, `34.95.230.108`, `35.247.220.234`, and `35.199.92.221`, PhishX's fixed sending IPs: a sender domain can be forged, the IP cannot. The domain option above still works. More: [Email delivery](../email_delivery.md#microsoft-365).

   Click **Next**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_004.png)

6. Under **Security restrictions**, select **Reject email messages if they aren't sent over TLS**.

   Click **Next**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_005.png)

7. In **Review connector**.

   Click **Create connector**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_006.png)

8. Under **Connector created**.

   Click **Done**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_007.png)

9. **Only if your domain's MX record does not point to Microsoft 365** (for example, an email gateway in front of Microsoft 365). If your MX points to Microsoft 365, skip this step: Enhanced Filtering is not needed and can make Microsoft evaluate the wrong IP. Never add PhishX's IPs to the IPs to skip. More: [Email delivery](../email_delivery.md#microsoft-365).

   Access the new **Microsoft Defender**.

   Go to **Email & Collaboration** -> **Policy & Rules**.

   Go to **Threat policies**.

   Go to **Rules** -> **Enhanced Filtering**.

   [Microsoft Defender](https://security.microsoft.com/skiplisting)

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_101.png)

   [Reference](https://learn.microsoft.com/en-us/Exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/enhanced-filtering-for-connectors)

   Under **IP addresses to skip**, select **Automatically detect and skip the last IP address**.

   Under **Apply to these users**, select **Apply to entire organization**.

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_102.png)

   Request the initial configuration and testing from the Customer Success team.
