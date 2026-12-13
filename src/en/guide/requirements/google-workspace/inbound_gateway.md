---
title: Inbound Gateways
tags:
  - Requirements
  - Google
  - Workspace
  - Gmail
---

# Inbound Gateways

::: warning Use one of the two
Use **either** the inbound gateway **or** the [email allowlist](./e-mail_whitelist.md), not both: Google ignores the allowlist for an IP that is also an inbound gateway. The inbound gateway is the recommended one. Why and how: [Email delivery](../email_delivery.md#google-workspace).
:::

## Summary

1. Add our current list of IPs to your **Inbound Gateways List**: [IPs](../ips.html#separated-by-commas)

## Settings

1. Go to **Spam, phishing and malware**.

   [Spam, phishing and malware](https://admin.google.com/u/0/ac/apps/gmail/spam)

   ![Spam, phishing and malware](https://cdn.phishx.io/phishx-docs/images/google_workplace_008.png)

2. Edit **Inbound Gateways List**.

   [Reference](https://support.google.com/a/answer/60730)

3. Add our current list of IPs: [IPs](../ips.html#separated-by-lines)

   ![Inbound Gateways List](https://cdn.phishx.io/phishx-docs/images/google_workplace_007.png)

4. Click **Save**.
