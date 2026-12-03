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

9. Access the new **Microsoft Defender**.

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
