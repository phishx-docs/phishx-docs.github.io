---
title: Conectores
tags:
  - Requisitos
  - Microsoft
  - Office
  - 365
---

# Conectores

::: tip Envíos Directos
El envío mediante Conectores es opcional cuando no es posible configurar las capas tradicionales de seguridad con nuestras IPs y Dominios en sus respectivas listas de permitidos. Algunas funcionalidades pueden no funcionar correctamente debido a las limitaciones del envío directo mediante Conectores.
:::

## Resumen

1. Cree un Nuevo Conector en **Flujo de correo** -> **Conectores**. Agregue nuestra lista actual de Dominios: [Dominios](../domains.html#separado-por-lineas)

## Configuración

1. Acceda al nuevo **Microsoft 365 Exchange admin center**.

   [Exchange Admin Center](https://admin.exchange.microsoft.com/#/homepage)

2. Vaya a **Conectores** en el menú: **Flujo de correo** -> **Conectores**.

   [Referencia](https://docs.microsoft.com/es-es/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/use-connectors-to-configure-mail-flow)

   Haga clic en **Agregar un conector**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_001.png)

3. En **Nuevo conector** -> **Conexión de**, seleccione **Organización asociada**.

   Haga clic en **Siguiente**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_002.png)

4. En **Nombre del conector** -> **Nombre**, ingrese "PhishX" y seleccione **Habilitar**.

   Haga clic en **Siguiente**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_003.png)

5. En **Autenticando correo electrónico enviado**, seleccione **Comprobar que el dominio de envío coincide con uno de los siguientes dominios**. Agregue nuestra lista de Dominios: [Dominios](../domains.html#separado-por-lineas).

   Haga clic en **Siguiente**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_004.png)

6. En **Restricciones de seguridad**, seleccione **Rechazar los mensajes de correo electrónico si no se envían mediante TLS**.

   Haga clic en **Siguiente**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_005.png)

7. En **Resumen del conector**.

   Haga clic en **Crear conector**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_006.png)

8. En **Conector creado**.

   Haga clic en **Listo**.

   ![Exchange Admin Center](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_007.png)

9. Acceda al nuevo **Microsoft Defender**.

   Vaya a **Email & Collaboration** -> **Policy & Rules**.

   Vaya a **Threat policies**.

   Vaya a **Rules** -> **Enhanced Filtering**.

   [Microsoft Defender](https://security.microsoft.com/skiplisting)

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_101.png)

   [Referencia](https://learn.microsoft.com/en-us/Exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/enhanced-filtering-for-connectors)

   En **IP addresses to skip**, seleccione **Automatically detect and skip the last IP address**.

   En **Apply to these users**, seleccione **Apply to entire organization**.

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_exchange_connectors_102.png)

   Solicite la configuración y las pruebas iniciales al equipo de Customer Success.
