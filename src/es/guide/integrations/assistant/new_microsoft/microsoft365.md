---
title: Microsoft Outlook - Configuración de Microsoft 365
tags:
  - Integraciones
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Microsoft Outlook - Configuración de Microsoft 365

::: tip Replicación a dispositivos
Después de instalar un complemento, aparecerá en los dispositivos clientes web y de escritorio en unas horas.
:::

## Configuración

1. Acceda al **Microsoft 365 admin center** en: [Microsoft 365 admin center](https://admin.microsoft.com/).

   ![Microsoft Assistant](https://cdn.phishx.io/phishx-docs/images/microsoft_assistant_102.png)

2. Acceda a **Settings**, **Integrated apps** y **Add-ins** en: [Microsoft 365 Add-ins](https://admin.microsoft.com/Adminportal/Home#/Settings/AddIns).

   Cree uno nuevo en **Deploy Add-in**.

   ![Microsoft Assistant](https://cdn.phishx.io/phishx-docs/images/microsoft_assistant_103.png)

   Haga clic en **Next**.

   ![Microsoft Assistant](https://cdn.phishx.io/phishx-docs/images/microsoft_assistant_104.png)

   Haga clic en **Deploy a custom add-in** y **Upload custom apps**.

   En **Choose how to upload the add-in**, haga clic en **I have a URL for the manifest file** y agregue la URL de [PhishX Assistant](https://cdn.phishx.io/assistant/microsoft365/new_outlook/manifest.xml).

   ![Microsoft Assistant](https://cdn.phishx.io/phishx-docs/images/microsoft_assistant_105.png)

   Haga clic en **Upload**.

   En **Configure add-in** y **Assign Users**, elija el público objetivo. Después de las validaciones, elija **Everyone**.

   En **Configure add-in** y **Deployment Method**, elija **Fixed (default)**.

   ![Microsoft Assistant](https://cdn.phishx.io/phishx-docs/images/microsoft_assistant_106.png)

   Haga clic en **Deploy**.

   **Nota: La implementación puede tardar varias horas en Microsoft 365.**

3. Visualice la configuración del **Add-in**.

   ![Microsoft Assistant](https://cdn.phishx.io/phishx-docs/images/microsoft_assistant_101.png)
