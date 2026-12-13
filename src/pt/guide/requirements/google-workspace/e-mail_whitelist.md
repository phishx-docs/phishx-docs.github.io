---
title: E-mails Permitidos
tags:
  - Requisitos
  - Google
  - Workspace
  - Gmail
---

# Lista de e-mails permitidos

::: warning Use uma das duas
Use **ou** esta lista de permitidos **ou** o [gateway de entrada](./inbound_gateway.md), não as duas: o Google ignora a lista de permitidos para um IP que também é gateway de entrada. O gateway de entrada é o recomendado. Por que e como: [Entrega de E-mail](../email_delivery.md#google-workspace).
:::

## Resumo

1. Adicionar nossa lista atual de IPs na sua **Lista de e-mails permitidos**: [IPs](../ips.html#separado-por-virgulas)

## Configurações

1. Ir para **Spam, phishing e malware**.

   [Spam, phishing e malware](https://admin.google.com/u/0/ac/apps/gmail/spam)

   ![Spam, phishing e malware](https://cdn.phishx.io/phishx-docs/images/google_workplace_005.png)

2. Editar **Lista de e-mails permitidos**.

   [Referência](https://support.google.com/a/answer/60751)

3. Adicionar nossa lista atual de IPs: [IPs](../ips.html#separado-por-virgulas)

   ![Lista de e-mails permitidos](https://cdn.phishx.io/phishx-docs/images/google_workplace_006.png)

4. Clicar **Salvar**.
