---
layout: TableLayout-3-33_33_34
title: Comunicaciones
tags:
  - Requisitos
---

# Comunicaciones

::: tip Consejo
Todos los servidores Web de PhishX utilizan certificados SSL.
:::

## Campañas (**Mensajes**)

<br>

| ORIGEN                | DESTINO                  |    SERVICIO     |
| :-------------------- | :----------------------- | :-------------: |
| PROVEEDORES DE PHISHX | USUARIOS                 |        -        |
| USUARIOS              | SERVIDORES WEB DE PHISHX | 443/TCP (HTTPS) |

## Portal Administrativo (**PhishX**)

<br>

| ORIGEN                   | DESTINO                  |    SERVICIO     |
| :----------------------- | :----------------------- | :-------------: |
| USUARIOS ADMINISTRATIVOS | SERVIDORES WEB DE PHISHX | 443/TCP (HTTPS) |

## Portal de Usuarios (**My PhishX**)

<br>

| ORIGEN   | DESTINO                  |    SERVICIO     |
| :------- | :----------------------- | :-------------: |
| USUARIOS | SERVIDORES WEB DE PHISHX | 443/TCP (HTTPS) |
