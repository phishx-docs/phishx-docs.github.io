---
title: Gateways de Entrada
tags:
  - Requisitos
  - Google
  - Workspace
  - Gmail
---

# Gateways de Entrada

::: warning Use una de las dos
Use **o bien** la puerta de enlace de entrada **o bien** la [lista de correos permitidos](./e-mail_whitelist.md), no ambas: Google ignora la lista de permitidos para una IP que también es puerta de enlace de entrada. La puerta de enlace de entrada es la recomendada. Por qué y cómo: [Entrega de Correo Electrónico](../email_delivery.md#google-workspace).
:::

## Resumen

1. Agregue nuestra lista actual de IPs a su **Lista de Gateways de Entrada**: [IPs](../ips.html#separado-por-comas)

## Configuración

1. Vaya a **Spam, phishing y malware**.

   [Spam, phishing y malware](https://admin.google.com/u/0/ac/apps/gmail/spam)

   ![Spam, phishing y malware](https://cdn.phishx.io/phishx-docs/images/google_workplace_008.png)

2. Edite **Lista de Gateways de Entrada**.

   [Referencia](https://support.google.com/a/answer/60730)

3. Agregue nuestra lista actual de IPs: [IPs](../ips.html#separado-por-lineas)

   ![Lista de Gateways de Entrada](https://cdn.phishx.io/phishx-docs/images/google_workplace_007.png)

4. Haga clic en **Guardar**.
