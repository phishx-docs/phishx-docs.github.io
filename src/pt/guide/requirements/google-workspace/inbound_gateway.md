---
title: Gateways de Entrada
tags:
  - Requisitos
  - Google
  - Workspace
  - Gmail
---

# Gateways de Entrada

::: warning Use uma das duas
Use **ou** o gateway de entrada **ou** a [lista de e-mails permitidos](./e-mail_whitelist.md), não as duas: o Google ignora a lista de permitidos para um IP que também é gateway de entrada. O gateway de entrada é o recomendado. Por que e como: [Entrega de E-mail](../email_delivery.md#google-workspace).
:::

## Resumo

1. Adicionar nossa lista atual de IPs na sua **Lista de Gateways de Entrada**: [IPs](../ips.html#separado-por-virgulas)

## Configurações

1. Ir para **Spam, phishing e malware**.

   [Spam, phishing e malware](https://admin.google.com/u/0/ac/apps/gmail/spam)

   ![Spam, phishing e malware](https://cdn.phishx.io/phishx-docs/images/google_workplace_008.png)

2. Editar **Lista de Gateways de Entrada**.

   [Referência](https://support.google.com/a/answer/60730)

3. Adicionar nossa lista atual de IPs: [IPs](../ips.html#separado-por-linhas)

   ![Lista de Gateways de Entrada](https://cdn.phishx.io/phishx-docs/images/google_workplace_007.png)

4. Clicar **Salvar**.
