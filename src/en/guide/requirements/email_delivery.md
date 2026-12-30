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
Updated: 20261230. PhishX sends email from **fixed, exclusive IPs**. Add **all** 6 email IPs of the
[IPs](/en/guide/requirements/ips#email-providers) page to your settings, including the two direct-sending IPs (`34.95.160.116`, `34.95.230.108`) and the two dedicated **PhishX MTA** IPs (`35.247.220.234`, `35.199.92.221`, with PTR/FCrDNS `mta1.phishx.io` and `mta2.phishx.io`).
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
| **PhishX MTA** (traditional MX path, dedicated PTR/FCrDNS & TLS 1.3 PQC)        | Standard MX route of your organization (SEG, M365, Google, On-Prem), port 25 + TLS            | `35.247.220.234` (`mta1.phishx.io`) and `35.199.92.221` (`mta2.phishx.io`) |
| **Direct send** (Microsoft 365 and Google Workspace, when enabled)              | Straight into your organization's Microsoft 365 or Google Workspace, port 25, always with TLS | `34.95.160.116` and `34.95.230.108` |
| **Email provider** (SendGrid)                                                   | Through our email provider, from IPs exclusive to PhishX                                      | 2 SendGrid IPs (`168.245.39.85` and `149.72.191.22`) in [IPs](/en/guide/requirements/ips#email-providers) |

The sending method (`SendGrid`, `PhishX Direct`, `PhishX MTA`, or `Hybrid`) is set in your company's configuration at PhishX. **PhishX MTA** messages leave from dedicated **PTR/FCrDNS** hosts (`mta1.phishx.io` / `mta2.phishx.io`) with post-quantum preferred **STARTTLS** (`X25519MLKEM768`), **DKIM** signed for the sender domain, and **aligned SPF** (`bounces.<domain>` for PhishX domains or `pxm.<domain>` via 3 CNAME records for custom client domains). All sending IPs are fixed.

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

If your policy already exists, add the direct-sending and PhishX MTA IPs with PowerShell:

```powershell
Connect-ExchangeOnline
Get-ExoPhishSimOverrideRule | Set-ExoPhishSimOverrideRule -AddSenderIpRanges 34.95.160.116,34.95.230.108,35.247.220.234,35.199.92.221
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
   `34.95.160.116`, `34.95.230.108`, `35.247.220.234`, and `35.199.92.221`.
4. **Security restrictions**: **Reject email messages if they aren't sent over TLS**.

Step by step with pictures: [Connectors](/en/guide/requirements/microsoft-365/connectors).

::: warning Enhanced Filtering for Connectors
Turn on **Enhanced Filtering** only if your domain's MX record does **not** point to Microsoft 365 (for example, an
email gateway in front of Microsoft 365). Do not add PhishX's IPs to the list of IPs to skip.
:::

### 4. Secure Email Gateways (Proofpoint, Mimecast, Cisco ESA, FortiMail) and firewalls

If an email gateway (SEG) or firewall sits in front of your mailbox provider:
- Add all email IPs (including `35.247.220.234` and `35.199.92.221` for PhishX MTA, and `34.95.160.116` / `34.95.230.108` for direct send) to your **IP Allow / Safe List** and exempt them from greylisting and anti-spoofing/impersonation checks.
- For rules matching **Envelope-From (`MAIL FROM`)**, allow the return-path subdomain (`bounces.<domain>` / `*.<domain>`, or `pxm.<your-domain>` for 3-CNAME custom domains).
- Bypass **URL Rewriting / Click-Time Protection** and **Attachment Sandboxing** for our IPs/domains to prevent automated false clicks in campaign reports.
- On **Microsoft 365 behind a SEG**, enable **Enhanced Filtering for Connectors (Skip Listing)** on the inbound M365 connector so Defender sees the real PhishX IP for Advanced Delivery.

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
