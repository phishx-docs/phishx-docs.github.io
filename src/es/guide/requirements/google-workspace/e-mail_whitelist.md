---
title: Correos Permitidos
tags:
  - Requisitos
  - Google
  - Workspace
  - Gmail
---

# Lista de correos electrónicos permitidos

::: warning Use una de las dos
Use **o bien** esta lista de permitidos **o bien** la [puerta de enlace de entrada](./inbound_gateway.md), no ambas: Google ignora la lista de permitidos para una IP que también es puerta de enlace de entrada. La puerta de enlace de entrada es la recomendada. Por qué y cómo: [Entrega de Correo Electrónico](../email_delivery.md#google-workspace).
:::

## Resumen

1. Agregue nuestra lista actual de IPs a su **Lista de correos electrónicos permitidos**: [IPs](../ips.html#separado-por-comas)

## Configuración

1. Vaya a **Spam, phishing y malware**.

   [Spam, phishing y malware](https://admin.google.com/u/0/ac/apps/gmail/spam)

   ![Spam, phishing y malware](https://cdn.phishx.io/phishx-docs/images/google_workplace_005.png)

2. Edite **Lista de correos electrónicos permitidos**.

   [Referencia](https://support.google.com/a/answer/60751)

3. Agregue nuestra lista actual de IPs: [IPs](../ips.html#separado-por-comas)

   ![Lista de correos electrónicos permitidos](https://cdn.phishx.io/phishx-docs/images/google_workplace_006.png)

4. Haga clic en **Guardar**.
