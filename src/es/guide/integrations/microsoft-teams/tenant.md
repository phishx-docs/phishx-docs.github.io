---
title: Microsoft Teams - Tenant
tags:
  - Integraciones
  - Microsoft
  - Teams
---

# Microsoft Teams - Tenant

::: tip Cuenta administrativa
Para modificar la configuración del Tenant y registrar una nueva aplicación, necesita utilizar una cuenta administrativa.
:::

## Configuración

1. Acceder al **Portal de Azure** en: [Portal de Azure](https://portal.azure.com/).

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_001.png)

2. Acceder a **Tenant Properties** en: [Tenant Properties](https://portal.azure.com/#view/Microsoft_AAD_IAM/TenantProperties.ReactView).

   Copiar el **Nombre del Tenant**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_002.png)

3. Acceder a **App registrations** en: [App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_003.png)

   Ir a **All applications**.

   Crear una nueva en **New registration**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_004.png)

   **Name**: PhishX-Teams

   **Who can use this application or access this API?**: Accounts in this organizational directory only (... only - Single tenant)

   **Redirect URI (optional)**: Web - https://{subdomain}.phishx.io/live/api/v1/msteams

   Hacer clic en **Register**.

4. Ir a **Certificates & secrets** y **Client secrets**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_006.png)

   Crear uno nuevo en **New client secret**.

   **Description**: PhishX-Teams-2024

   **Expires**: 730 days (24 months)

   Hacer clic en **Add**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_007.png)

   Copiar el **Valor del Secreto de Cliente**.

   Copiar la **Fecha de Expiración del Secreto**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_006.png)

5. Ir a **API permissions**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_008.png)

   Agregar los permisos de aplicación de Microsoft Graph en **Add a permission**.

   ChannelMember.Read.All

   Group.Read.All

   TeamMember.Read.All

   User.ReadBasic.All

   Otorgar el consentimiento administrativo en **Grant admin consent for ...**.

6. Ir a **Overview**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_009.png)

   Copiar el **ID de Cliente** de **Application (client) ID**.

   Copiar el **ID del Tenant** de **Directory (tenant) ID**.

7. Acceder a la **Plataforma PhishX**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_101.png)

   Ir a **Integraciones**, **Microsoft Teams** y **Entornos**.

   Hacer clic en **Acciones** y **Editar**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_102.png)

   Ingresar los datos copiados de Azure.

   **Nombre del Tenant**
   **Valor del Secreto de Cliente**
   **Fecha de Expiración del Secreto**
   **ID de Cliente**
   **ID del Tenant**

   Definir qué **dominios** estarán permitidos.

   Hacer clic en **Actualizar**.

   ![Microsoft Teams](https://cdn.phishx.io/phishx-docs/images/microsoft_teams_103.png)
