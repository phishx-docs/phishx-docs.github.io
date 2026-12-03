---
title: Filtro de spam
tags:
  - Requisitos
  - Microsoft
  - Office
  - 365
---

# Filtro de spam

## Resumen

1. Cree un nuevo Filtro de Spam en **protección** -> **filtro de spam**. Agregue nuestra lista actual de dominios: [Dominios](../domains.html#separado-por-punto-y-coma)

## Configuración

1. Acceda al **Microsoft 365 Exchange admin center** actual.

   [Exchange Admin Center](https://outlook.office365.com/ecp/)

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_365_10.webp)

2. Vaya a **filtro de spam** en el menú: **protección** -> **filtro de spam**.

   Agregue uno nuevo. Haga clic en **+**.

   [Referencia](https://docs.microsoft.com/es-es/microsoft-365/security/office-365-security/configure-your-spam-filter-policies)

   ![Nuevo Conector](https://cdn.phishx.io/phishx-docs/images/microsoft_365_11.webp)

3. En **nueva política de filtro de spam** -> **\*Nombre**, ingrese "PhishX".

   ![Nombre](https://cdn.phishx.io/phishx-docs/images/microsoft_365_12.webp)

4. En **nueva política de filtro de spam** -> **Lista de dominios permitidos** -> **Entregar siempre correo electrónico de los siguientes dominios en la bandeja de entrada**.

   Haga clic en **+**.

5. En **agregar dominio permitido**, agregue nuestra lista actual de dominios: [Dominios](../domains.html#separado-por-punto-y-coma).

   Haga clic en **Aceptar**.

   ::: tip Consejo
   Elimine todos los espacios adicionales después de pegar.
   :::

   ![agregar dominio permitido](https://cdn.phishx.io/phishx-docs/images/microsoft_365_13.webp)

   ![agregar dominio permitido](https://cdn.phishx.io/phishx-docs/images/microsoft_365_14.webp)

6. En **nueva política de filtro de spam** -> **Aplicar a**, seleccione **El dominio del destinatario es** y agregue sus propios dominios.

   Haga clic en **Aceptar**.

   ![Aplicar a](https://cdn.phishx.io/phishx-docs/images/microsoft_365_15.webp)

   ![Aplicar a](https://cdn.phishx.io/phishx-docs/images/microsoft_365_16.webp)

7. Haga clic en **Guardar**.

   ![Actualización completa](https://cdn.phishx.io/phishx-docs/images/microsoft_365_17.webp)

   ![Información](https://cdn.phishx.io/phishx-docs/images/microsoft_365_18.webp)

   ![Conector creado](https://cdn.phishx.io/phishx-docs/images/microsoft_365_19.webp)

   ![filtro de spam](https://cdn.phishx.io/phishx-docs/images/microsoft_365_20.webp)
