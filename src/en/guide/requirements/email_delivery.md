---
title: Email Delivery
tags:
  - Requirements
  - Email
  - Microsoft
  - Google
---

# Email Delivery

::: tip Tip
Updated: 20261212. PhishX sends email from **fixed, exclusive IPs**. Add **all** the email IPs of the
[IPs](/en/guide/requirements/ips#email-providers) page to your settings, including the two new direct-sending IPs.
:::

## Summary

1. Copy our information:
   - Email IPs: [IPs](/en/guide/requirements/ips#email-providers)
   - Domains: [Domains](/en/guide/requirements/domains)
2. Configure your environment:
   - **Microsoft 365**: Advanced delivery policy (recommended) and Connection filter.
   - **Google Workspace**: Inbound gateway (recommended) and approved senders list.
3. Verify: send a validation campaign and check the headers of the received message.

## How PhishX sends

| Destination                                                                     | How the message arrives                                                                       | Source IPs                          |
| :------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------- | :---------------------------------- |
| Direct send (Microsoft 365 and Google Workspace, when enabled for your company) | Straight into your organization's Microsoft 365 or Google Workspace, port 25, always with TLS | `34.95.160.116` and `34.95.230.108` |
| Email provider (default)                                                        | Through our email provider, from IPs exclusive to PhishX                                      | Email provider IPs                  |

The sending method is set in your company's configuration at PhishX. Direct-send messages are signed with **DKIM** of the sender's domain and authorized by that domain's **SPF** (the two fixed IPs). The direct-sending IPs are fixed: they do not change
when our infrastructure is updated.

::: warning Attention
If your organization allowed PhishX's old direct-sending IPs (IPs that used to change), replace them with the two
fixed IPs above.
:::

## Microsoft 365

### 1. Advanced delivery policy (recommended)

Makes sure simulations are not filtered, quarantined or removed (ZAP), and that their links are not blocked. A
message is recognized when **one domain** and **one sending IP** of the policy match the message.

1. Open **Microsoft Defender**: **Email & collaboration** -> **Policies & rules** -> **Threat policies** ->
   **Advanced delivery** -> **Phishing simulation**.

   [Microsoft Defender](https://security.microsoft.com/advanceddelivery)

2. In **Domains**, add our sender domains [Domains](/en/guide/requirements/domains#separated-by-lines) and the
   domains of the [FQDN - MAIL FROM](/en/guide/requirements/domains#fqdn-mail-from) table.

3. In **Sending IPs**, add **all** the email IPs: [IPs](/en/guide/requirements/ips#email-providers).

4. Click **Save**.

Step by step with pictures: [Advanced delivery policy](/en/guide/requirements/microsoft-defender/advanced_delivery).

::: tip Portal limits
The portal accepts up to **50 domains** and **10 sending IPs**. Our email IPs fit within that limit. The two domain lists add up to 50 entries, the portal maximum: if you run out
of room, prioritize the domains used in your campaigns.
:::

If your policy already exists, add the two direct-sending IPs with PowerShell:

```powershell
Connect-ExchangeOnline
Get-ExoPhishSimOverrideRule | Set-ExoPhishSimOverrideRule -AddSenderIpRanges 34.95.160.116,34.95.230.108
Get-ExoPhishSimOverrideRule | Format-List Domains,SenderIpRanges
```

[Reference](https://learn.microsoft.com/en-us/defender-office-365/advanced-delivery-policy-configure)

### 2. Connection filter

Add **all** the email IPs to the **IP Allow List** of the default connection filter policy.

Step by step: [Connection filter](/en/guide/requirements/microsoft-365/connection_filter).

### 3. Partner connector (optional)

Use it only if your organization requires external senders to be identified by a connector, or PhishX to be treated as a partner organization. With fixed IPs, the connector can identify PhishX **by its
source IP**:

1. **Mail flow** -> **Connectors** -> **Add a connector**.
2. **Connection from**: **Partner organization**.
3. **Authenticating sent email**: **By verifying that the IP address of the sending server matches**, with
   `34.95.160.116` and `34.95.230.108`.
4. **Security restrictions**: **Reject email messages if they aren't sent over TLS**.

Step by step with pictures: [Connectors](/en/guide/requirements/microsoft-365/connectors).

::: warning Enhanced Filtering for Connectors
Turn on **Enhanced Filtering** only if your domain's MX record does **not** point to Microsoft 365 (for example, an
email gateway in front of Microsoft 365). Do not add PhishX's IPs to the list of IPs to skip.
:::

### 4. Your own gateways and firewalls

If an email gateway or firewall has an IP allow list, add the two direct-sending IPs to it too.

## Google Workspace

Use **one** of the two options below for the IPs. Google ignores the email allowlist for an IP that is also in the
inbound gateway list.

### 1. Inbound gateway (recommended)

With our IPs as an inbound gateway, Gmail treats those IPs as part of your mail flow: instead of them, it evaluates
(SPF and spam) the previous IP recorded in the message's `Received` headers. This setting applies to the whole
domain.

1. Open the **Google Admin Console**: **Apps** -> **Google Workspace** -> **Gmail** -> **Spam, phishing and malware**.

   [Spam, phishing and malware](https://admin.google.com/ac/apps/gmail/spam)

2. In **Inbound gateway**, click **Configure** (or **Edit**).

3. In **Gateway IPs**, add **all** the email IPs: [IPs](/en/guide/requirements/ips#separated-by-lines).

4. In the options:
   - **Reject all mail not from gateway IPs**: leave it **unchecked**. When checked, it refuses mail from **every** other sender to your
     organization.
   - **Automatically detect external IP**: keep it as your organization has it today.
   - **Disable Gmail spam evaluation on mail from this gateway; only use header value**: leave it **unchecked**; PhishX does not send a spam
     score header.

5. **Require TLS for connections from the email gateways listed above** is optional.

6. Click **Save**. The change can take up to 24 hours.

Step by step with pictures: [Inbound Gateways](/en/guide/requirements/google-workspace/inbound_gateway).

[Reference](https://support.google.com/a/answer/60730)

### 2. Email allowlist (alternative)

Use it instead of the inbound gateway, not together with it: [Email allowlist](/en/guide/requirements/google-workspace/e-mail_whitelist).

### 3. Approved senders

Create the **PhishX** list with our domains and bypass the spam filters for it: [Spam](/en/guide/requirements/google-workspace/spam).

## Verification

Send a validation campaign to a test mailbox and open the headers of the received message.

**Microsoft 365** (Outlook: **File** -> **Properties**, or the [Message Header Analyzer](https://mha.azurewebsites.net/)):

- `Authentication-Results`: `dkim=pass` with `header.d=` equal to the sender's domain.
- `compauth=pass`.
- With advanced delivery configured, the message reaches the **Inbox** and raises no alert.

**Google Workspace** (Gmail: **Show original**):

- Direct send: `DKIM: 'PASS'` with the sender's domain (SPF is not evaluated when our IPs are in the inbound gateway).
- The message reaches the **Inbox**, without the suspicious-message warning.

If something does not work, send the full headers to the [Customer Success](mailto:cs@phishx.io) team.
