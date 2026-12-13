---
title: Email Whitelist
tags:
  - Requirements
  - Google
  - Workspace
  - Gmail
---

# Email whitelist

::: warning Use one of the two
Use **either** this allowlist **or** the [inbound gateway](./inbound_gateway.md), not both: Google ignores the allowlist for an IP that is also an inbound gateway. The inbound gateway is the recommended one. Why and how: [Email delivery](../email_delivery.md#google-workspace).
:::

## Summary

1. Add our current list of IPs to your **Email whitelist**: [IPs](../ips.html#separated-by-commas)

## Settings

1. Go to **Spam, phishing and malware**.

   [Spam, phishing and malware](https://admin.google.com/u/0/ac/apps/gmail/spam)

   ![Spam, phishing and malware](https://cdn.phishx.io/phishx-docs/images/google_workplace_005.png)

2. Edit **Email whitelist**.

   [Reference](https://support.google.com/a/answer/60751)

3. Add our current list of IPs: [IPs](../ips.html#separated-by-commas)

   ![Email whitelist](https://cdn.phishx.io/phishx-docs/images/google_workplace_006.png)

4. Click **Save**.
