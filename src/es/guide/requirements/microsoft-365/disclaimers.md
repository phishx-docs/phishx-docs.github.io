---
title: Avisos Legales
tags:
  - Requisitos
  - Microsoft
  - Office
  - 365
---

# Avisos Legales

::: tip Los Avisos Legales son opcionales
Todo mensaje externo a la organización puede ser modificado opcionalmente para informar a la persona que tenga el debido cuidado al leer y acceder al contenido. La inclusión o eliminación de este aviso es opcional y puede influir en los resultados de sus campañas.
:::

## Resumen

1. Edite su regla de transporte predeterminada en **Exchange admin center** -> **Mail flow** -> **Rules**. Agregue nuestra lista actual de Dominios: [Dominios](../domains.html#separado-por-lineas)

## Configuración

1. Acceda al **Exchange admin center**.

   Acceda a **Mail flow** en **Rules**.

   NOTA: Tenemos un script de ejemplo que puede ayudar. [Script](https://cdn.phishx.io/test/messagewarning.txt).

   [Disclaimers](https://admin.exchange.microsoft.com/#/transportrules)

   ![Avisos Legales](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_001.png)

2. **Edite su regla predeterminada** o **cree una nueva**

   Haga clic en **Add a rule** y **Create a new rule**.

   [Referencia](https://learn.microsoft.com/es-es/exchange/security-and-compliance/mail-flow-rules/disclaimers-signatures-footers-or-headers#use-the-eac-to-add-a-disclaimer-or-other-email-header-or-footer)

3. Configure **Set rule conditions**.

   En **Name**, agregue el nombre **PhishX**.

   En **Apply this rule if**, elija **The sender** y **domain is**. Haga clic en **Edit condition**.

   Agregue nuestra lista actual de dominios: [Dominios](../domains.html#separado-por-lineas)

   **Observación**: Es necesario ingresar un dominio a la vez en el formato **phishx.io**.

   ![Avisos Legales](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_005.png)

   Haga clic en **+** y agregue una nueva condición. Elija **The sender**, **is external/internal** y **Outside the organization**.

   En **Do the following**, elija **Prepend the subject of the message with** y **specified prefix**. Haga clic en **Edit action**.

   Agregue un **espacio**.

   ![Avisos Legales](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_006.png)

4. Configure **Set rule settings**.

   En **Rule mode**, seleccione **Enforce** y **Stop processing more rules**.

   ![Avisos Legales](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_007.png)

5. Revise en **Review and finish**.

   ![Avisos Legales](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_008.png)

   Haga clic en **Finish**.

   ![Avisos Legales](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_009.png)

   Haga clic en **Done**.

6. Edite la regla y habilítela en **Enable or disable rule**.

   ![Avisos Legales](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_010.png)

7. Mueva la regla a **Prioridad 0**.

   ![Avisos Legales](https://cdn.phishx.io/phishx-docs/images/microsoft_disclaimers_001.png)
