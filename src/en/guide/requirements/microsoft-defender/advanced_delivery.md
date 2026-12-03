---
title: Advanced delivery policy
tags:
  - Requirements
  - Microsoft
  - Office
  - Defender
---

# Advanced delivery policy

::: tip Advanced delivery policy
To keep your organization secure by default, Exchange Online Protection (EOP) does not allow safe lists or bypassing filtering for messages that are suspicious or identified as malware or phishing. However, there are specific scenarios that require delivering unfiltered messages, such as third-party phishing simulations. The advanced delivery policy in EOP prevents inbound messages in these specific scenarios from being filtered.
:::

## Summary

1. Edit the **Advanced delivery policy** under **Policies & rules** -> **Threat policies** -> **Advanced delivery**. Add our current list of domains: [Domains](../domains.html#separated-by-lines) and IPs [IPs](../ips.html#separated-by-lines)

## Settings

1. Access the current **Microsoft Defender**.

   Access the **Advanced delivery policy** under **Policies & rules** -> **Threat policies** -> **Advanced delivery**.

   Note: We have a sample script that can help. [Script](https://cdn.phishx.io/test/advanceddelivery.txt).

   [Microsoft Defender](https://security.microsoft.com/advanceddelivery)

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_001.png)

2. Edit the **Advanced delivery policy**.

   Click **Phishing simulation**.

   Click **Add**.

   [Reference](https://learn.microsoft.com/en-us/microsoft-365/security/office-365-security/advanced-delivery-policy-configure?view=o365-worldwide)

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_002.png)

3. Add the **Domains**.

   Add our current list of FQDN - Mail From domains: [FQDN - MAIL FROM](../domains.html#fqdn-mail-from)

   **Note**: You must enter one domain at a time in the format **phishx.io**. Press **Enter** to insert the domain.

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_003.png)

4. Add the **Sending IPs**.

   Add our current list of IPs: [IPs](../ips.html#separated-by-lines)

   **Note**: You must enter one IP at a time. Press **Enter** to insert the IP.

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_004.png)

5. Finish the settings.

   Click **Save**.

   Click **Close**.

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_005.png)

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_006.png)
