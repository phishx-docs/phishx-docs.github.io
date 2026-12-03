---
title: Google Chat - Tenant
tags:
  - Integraciones
  - Google
  - Chat
---

# Google Chat - Tenant

::: tip Cuenta administrativa
Para modificar la configuración de Google Workspace y registrar una nueva aplicación, necesita utilizar una cuenta administrativa.
:::

## Configuración

1. Acceder a **Admin Console** en: [Admin Console](https://admin.google.com/ac/home).

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_001.png)

2. Acceder a **Manage Domains** en: [Manage Domains](https://admin.google.com/ac/domains/manage).

   Ir a **Account** -> **Domains** -> **Manage Domains**.

   Copiar los **dominios activos**.

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_002.png)

3. Acceder a **Domain-wide Delegation** en: [Domain-wide Delegation](https://admin.google.com/u/2/ac/owl/domainwidedelegation).

   [Referencia](https://support.google.com/a/answer/162106)

   Ir a **Security** -> **Access and Data Control** -> **API Controls** -> **Domain-wide Delegation**.

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_003.png)

   Crear uno nuevo en **Add new**.

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_004.png)

   **Client ID**: 114142889504512322596

   **OAuth Scopes**: copiar y pegar los siguientes alcances.

   ```
   https://www.googleapis.com/auth/chat.spaces.create,https://www.googleapis.com/auth/chat.messages.create,https://www.googleapis.com/auth/userinfo.profile,https://www.googleapis.com/auth/admin.directory.domain.readonly,https://www.googleapis.com/auth/admin.directory.user.readonly
   ```

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_005.png)

   Hacer clic en **Authorize**.

4. Opcionalmente, hacer clic en **View details** para visualizar los detalles.

   ![Google Chat](https://cdn.phishx.io/phishx-docs/images/google_chat_006.png)

5. Acceder a la **Plataforma PhishX** para continuar.
