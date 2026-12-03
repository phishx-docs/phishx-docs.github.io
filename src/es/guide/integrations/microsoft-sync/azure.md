---
title: Microsoft Sync - Azure
tags:
  - Integraciones
  - Microsoft
  - Azure
  - AD
  - 365
---

# Sincronización de Contactos de Microsoft - Azure

::: tip Configuración simplificada mediante PowerShell
La configuración del registro de aplicaciones es más sencilla mediante comandos en PowerShell.
:::

## Configuración

1. **Registrar una nueva aplicación** en: [App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).

   Hacer clic en **New registration**.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_201.png)

2. Configurar la nueva aplicación.

   En **Name**, ingresar: **PhishX - Azure Contacts Integration - 2026**

   En **Supported account types**, elegir de acuerdo con su organización: **Accounts in this organizational directory only (phishxmsdev only - Single tenant)**

   En **Redirect URI (optional)**, elegir el tipo **Web** e ingresar la URL con su subdominio: **https://{subdomain}.phishx.io/live/en/microsoftgraph**

   NOTA: Su **subdominio** de PhishX generalmente es el dominio principal de su sitio web. Consulte a nuestro soporte para confirmar.

   ```
   Site: www.phishx.io
   Subdomain: phishx
   ```

   Hacer clic en **Register**.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_202.png)

3. Acceder a **API permissions**.

   Verificar los permisos delegados predeterminados.

   Permisos delegados.

   ```
   User.Read
   ```

   Hacer clic en **Add a permission**.

   Seleccionar **Microsoft Graph**.

   Seleccionar **Application permissions**.

   Agregar los siguientes permisos.

   Permisos de la aplicación.

   ```
   User.Read.All
   Group.Read.All
   Application.Read.All
   ```

   Hacer clic en **Add a permission**.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_203.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_204.png)

   Sus permisos finales deben ser:

   ```
   User.Read
   User.Read.All
   Group.Read.All
   Application.Read.All
   ```

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_205.png)

4. Acceder a **Certificates & secrets**.

   Hacer clic en **Client Secrets**.

   Hacer clic en **New Client Secret**.

   En **Description**, ingresar: **PhishX-Azure-Contacts-2026**

   En **Expires**, seleccionar **730 days (24 months)**.

   Hacer clic en **Add**.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_206.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_207.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_208.png)

   Copiar el **Value** del secreto.

   ```
   **Secret Value**: Rt78Q~d3bwAdgiOJUPYFeFRv_...
   ```

5. **Generar su URL** de consentimiento en: [Asistente para Consentimiento de PhishX](helper/).
