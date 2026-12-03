---
title: Política de entrega avanzada
tags:
  - Requisitos
  - Microsoft
  - Office
  - Defender
---

# Política de entrega avanzada

::: tip Política de entrega avanzada
Para mantener su organización segura de forma predeterminada, Exchange Online Protection (EOP) no permite listas seguras ni la omisión de filtrado para mensajes sospechosos o identificados como malware o phishing. Sin embargo, existen escenarios específicos que requieren la entrega de mensajes sin filtrar, como las simulaciones de phishing de terceros. La política de entrega avanzada en EOP evita que los mensajes entrantes en estos escenarios específicos sean filtrados.
:::

## Resumen

1. Edite la **Política de entrega avanzada** en **Políticas y reglas** -> **Políticas de amenazas** -> **Entrega avanzada**. Agregue nuestra lista actual de dominios: [Dominios](../domains.html#separado-por-lineas) e IPs [IPs](../ips.html#separado-por-lineas)

## Configuración

1. Acceda al **Microsoft Defender** actual.

   Acceda a la **Política de entrega avanzada** en **Políticas y reglas** -> **Políticas de amenazas** -> **Entrega avanzada**.

   Nota: Contamos con un script de ejemplo que puede ayudar. [Script](https://cdn.phishx.io/test/advanceddelivery.txt).

   [Microsoft Defender](https://security.microsoft.com/advanceddelivery)

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_001.png)

2. Edite la **Política de entrega avanzada**.

   Haga clic en **Simulación de Phishing**.

   Haga clic en **Agregar**.

   [Referencia](https://learn.microsoft.com/es-es/microsoft-365/security/office-365-security/advanced-delivery-policy-configure?view=o365-worldwide)

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_002.png)

3. Agregue los **Dominios**.

   Agregue nuestra lista actual de dominios FQDN - Mail From: [FQDN - MAIL FROM](../domains.html#fqdn-mail-from)

   **Nota**: Es necesario ingresar un dominio a la vez en el formato **phishx.io**. Presione **Enter** para insertar el dominio.

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_003.png)

4. Agregue las **IPs de Envío**.

   Agregue nuestra lista actual de IPs: [IPs](../ips.html#separado-por-lineas)

   **Nota**: Es necesario ingresar una IP a la vez. Presione **Enter** para insertar la IP.

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_004.png)

5. Finalice la configuración.

   Haga clic en **Guardar**.

   Haga clic en **Cerrar**.

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_005.png)

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_advanced_delivery_006.png)
