---
title: Microsoft Sync - Asistente
tags:
  - Integraciones
  - Microsoft
  - Azure
  - AD
  - 365
---

## Configuración

1. Acceder a **Azure Active Directory** en: [Azure Active Directory](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview).

   Acceder a **Overview**.

   ![Azure Active Directory](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_helper_000.png)

   Copiar **Tenant Name**, **Tenant ID** y **Primary domain**.

   ```
   Tenant Name: phishxmsdev
   Tenant ID: bcb53ee9-0c7c-4768-86ea-...
   Primary domain: phishxmsdev.onmicrosoft.com
   ```

2. Acceder a **App registrations**. Elegir su **aplicación** en: [App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).

   Acceder a **Overview**.

   ![App registrations](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_helper_001.png)

   Copiar **Client ID** y **Object ID**.

   ```
   Application (client) ID: 63c62ddc-8a44-45f2-8ec9-...
   Object ID: a0a3cc0f-5351-4a38-892e-...
   ```

   Acceder a **Certificates & secrets**.

   ![Certificates & secrets](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_helper_002.png)

   Copiar el **Value** del secreto.

   NOTA: Si no es posible copiarlo, puede crear un nuevo secreto.

   ```
   Secret Value: Rt78Q~d3bwAdgiOJUPYFeFRv_...
   ```

3. Acceder al **Asistente para Consentimiento de PhishX** en: [Asistente para Consentimiento de PhishX](https://phishx.phishx.io/live/es/microsoftgraph/helper).

   ![Asistente para Consentimiento de PhishX](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_helper_010.png)

   Ingresar su **subdominio** de PhishX. Su subdominio generalmente es el dominio principal de su sitio web.

   ```
   Site: www.phishx.io
   Subdomain: phishx
   ```

   **Ingresar los datos copiados** en los campos correspondientes.

   Hacer clic en **Generar**.

   ![Asistente para Consentimiento de PhishX](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_helper_011.png)

   Copiar la URL de consentimiento en **URL** y acceder a ella.

   ![Asistente para Consentimiento de PhishX](https://cdn.phishx.io/phishx-docs/phishx_auth_001.png)

   Otorgar el consentimiento.

   Copiar la URL de estado en **Status** y acceder a ella.

   Verificar que el estado esté completo. El estado debe ser similar a la siguiente imagen:

   ![Asistente para Consentimiento de PhishX](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_102.png)

4. **Solicitar apoyo del equipo de PhishX** o **continuar configurando** su **Entorno de PhishX** en: [Configuración en PhishX](settings_phishx/).
