---
title: Webhook
tags:
  - Integrations
  - API
  - Audit
  - Webhook
---

# Webhook

## Settings

1. Access the **PhishX** platform.

In the sidebar menu, go to: **Settings** and **Company Profile**.

In the inner menu, go to: **Security**.

Expand **Webhook**.

![Webhook](https://cdn.phishx.io/phishx-docs/images/webhook_001.png)

Enable it under **Enabled**.

Set a **secret** under **Secret**.

**Note**: optionally, you can validate data integrity when receiving events.

Under **URL**, set the address of your infrastructure that will receive events via **POST**.

Enable **all audits** or select specific ones.

| Topic           | Description                                                                                                                                              |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Audit - API     | Captures calls made against the platform's APIs, mapping consumed endpoints, keys used, and request statuses.                                            |
| Audit - Access  | Logs access attempts and grants to resources, restricted areas, and features within the platform.                                                        |
| Audit - Changes | Tracks the lifecycle and modifications of critical entities (creation, editing, and deletion of data), including before and after states of the changes. |
| Audit - Login   | Monitors user authentication events, logging successful or failed login attempts, methods used (MFA/SSO), and connection context.                        |
| Audit - Logout  | Notifies the termination of active sessions initiated by the user, inactivity expiration, or administrative revocation.                                  |
| Audit - Error   | Notifies processing failures, execution errors, or operational exceptions for rapid and proactive triage of anomalies.                                   |

Click **Update**.

**Note**: we recommend having the infrastructure to receive events already configured.

## Sample Events

### Header

```json
[
 {"content-type", "application/json"},
 {"user-agent", "PhishX-Webhook-Dispatcher/1.0"},
 {"x-signature",
  "1b179ec6986d4c7e1a65de1c7d6b2fcb47597c3db218a01b20bd07fb1fc32305"},
 {"x-signature-timestamp", "1788994560"}
]
```

### Data

```json
{
 "data" => [
   {
     "data" => {
       "action" => "index",
       "ip" => nil,
       "path" => "/live/pt/results/dashboards",
       "session_id" => nil,
       "status" => "success",
       "subtype" => "live_view",
       "url" => "http://phishx.phishx.io/live/pt/results/dashboards",
       "user_agent" => nil,
       "user_email" => "pedro.vieira@phishx.io",
       "user_subdomain" => "phishx"
     },
     "id" => 1454687,
     "inserted_at" => "2026-09-09T22:55:46.000000",
     "status" => "success",
     "type" => "access"
   },
    {
     "data" => {
       "ip" => "177.117.240.167",
       "path" => "/live/en/auth/google/callback",
       "session_id" => "A761FBF51851E4DA410CB85727880F05",
       "status" => "success",
       "subtype" => "external",
       "url" => "https://auth.phishx.io/live/en/auth/google/callback",
       "user_agent" => "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36 Edg/152.0.0.0",
       "user_email" => "pedro.vieira@phishx.io",
       "user_subdomain" => "phishx"
     },
     "id" => 1454685,
     "inserted_at" => "2026-09-09T22:55:45.000000",
     "status" => "success",
     "type" => "login"
   }
 ]
}
```

### Optional Verification

You can optionally verify data integrity by validating the **data** with the **x-signature** and **x-signature-timestamp** information.

If you are interested, our **Customer Success** team can assist you.
