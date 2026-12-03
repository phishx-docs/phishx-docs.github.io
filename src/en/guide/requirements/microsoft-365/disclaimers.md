---
title: Disclaimers
tags:
  - Requirements
  - Microsoft
  - Office
  - 365
---

# Disclaimers

::: tip Disclaimers are optional
Every message external to the organization can optionally be modified to inform the person to exercise due caution when reading and accessing the content. Including or removing this disclaimer is optional and may influence the results of your campaigns.
:::

## Summary

1. Edit your default transport rule under **Exchange admin center** -> **Mail flow** -> **Rules**. Add our current list of Domains: [Domains](../domains.html#separated-by-lines)

## Settings

1. Access the **Exchange admin center**.

   Access **Mail flow** under **Rules**.

   NOTE: We have a sample script that can help. [Script](https://cdn.phishx.io/test/messagewarning.txt).

   [Disclaimers](https://admin.exchange.microsoft.com/#/transportrules)

   ![Disclaimers](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_001.png)

2. **Edit your default rule** or **create a new one**

   Click **Add a rule** and **Create a new rule**.

   [Reference](https://learn.microsoft.com/en-us/exchange/security-and-compliance/mail-flow-rules/disclaimers-signatures-footers-or-headers#use-the-eac-to-add-a-disclaimer-or-other-email-header-or-footer)

3. Configure **Set rule conditions**.

   Under **Name**, add the name **PhishX**.

   Under **Apply this rule if**, choose **The sender** and **domain is**. Click **Edit condition**.

   Add our current list of domains: [Domains](../domains.html#separated-by-lines)

   **Note**: It is necessary to enter one domain at a time in the **phishx.io** format.

   ![Disclaimers](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_005.png)

   Click **+** and add a new condition. Choose **The sender**, **is external/internal**, and **Outside the organization**.

   Under **Do the following**, choose **Prepend the subject of the message with** and **specified prefix**. Click **Edit action**.

   Add a **space**.

   ![Disclaimers](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_006.png)

4. Configure **Set rule settings**.

   Under **Rule mode**, select **Enforce** and **Stop processing more rules**.

   ![Disclaimers](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_007.png)

5. Review under **Review and finish**.

   ![Disclaimers](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_008.png)

   Click **Finish**.

   ![Disclaimers](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_009.png)

   Click **Done**.

6. Edit the rule and enable it under **Enable or disable rule**.

   ![Disclaimers](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_010.png)

7. Move the rule to **Priority 0**.

   ![Disclaimers](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_001.png)
