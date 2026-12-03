---
title: Google Chat - Tenant
tags:
  - Integrations
  - Google
  - Chat
---

# Google Chat - Tenant

::: tip Administrative account
To modify Google Workspace settings and register a new application, you need to use an administrative account.
:::

## Settings

1. Access the **Admin Console** at: [Admin Console](https://admin.google.com/ac/home).

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_001.png)

2. Access **Manage Domains** at: [Manage Domains](https://admin.google.com/ac/domains/manage).

   Go to **Account** -> **Domains** -> **Manage Domains**.

   Copy the **active domains**.

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_002.png)

3. Access **Domain-wide Delegation** at: [Domain-wide Delegation](https://admin.google.com/u/2/ac/owl/domainwidedelegation).

   [Reference](https://support.google.com/a/answer/162106)

   Go to **Security** -> **Access and Data Control** -> **API Controls** -> **Domain-wide Delegation**.

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_003.png)

   Create a new entry in **Add new**.

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_004.png)

   **Client ID**: 114142889504512322596

   **OAuth Scopes**: copy and paste the following scopes.

   ```
   https://www.googleapis.com/auth/chat.spaces.create,https://www.googleapis.com/auth/chat.messages.create,https://www.googleapis.com/auth/userinfo.profile,https://www.googleapis.com/auth/admin.directory.domain.readonly,https://www.googleapis.com/auth/admin.directory.user.readonly
   ```

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_005.png)

   Click **Authorize**.

4. Optionally, click **View details** to inspect the configuration.

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_006.png)

5. Access the **PhishX Platform** to continue.
