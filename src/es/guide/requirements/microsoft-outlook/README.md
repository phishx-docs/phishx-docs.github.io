---
layout: TableLayout-2-25_75
title: Microsoft Outlook
tags:
  - Requisitos
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Microsoft Outlook

::: tip Mensajes en su bandeja de entrada
Las direcciones de correo electrónico y los nombres de dominio en la Lista de Remitentes Seguros nunca se tratan como correo no deseado, independientemente del contenido del mensaje. Puede agregar sus contactos y otros corresponsales a la lista de Remitentes Seguros para confirmar que siempre recibirá sus mensajes en su bandeja de entrada.
:::

::: tip Descargue imágenes y contenido automáticamente
De forma predeterminada, Outlook no descarga imágenes ni otro contenido automáticamente, excepto cuando el contenido externo proviene de un sitio en la zona de Sitios de Confianza o de una dirección o dominio especificado en la Lista de Remitentes Seguros.
:::

## Resumen

1. Agregue nuestros dominios a su **Lista de Remitentes Seguros**. [Dominios](../domains.html#lista-de-remitentes-seguros)

2. Agregue cualquier dominio interno adicional a su **Lista de Remitentes Seguros**.

## Configuración

1. **Hable con su equipo interno** y **elija la mejor manera** de configurar su **Lista de Remitentes Seguros**.

   [Archivos de Plantilla Administrativa](https://www.microsoft.com/en-us/download/details.aspx?id=49030)

   [Herramienta de Personalización de Office](https://docs.microsoft.com/es-es/deployoffice/oct/oct-2016-help-overview)

| Método                                | Descripción                                                                                      |
| :------------------------------------ | :----------------------------------------------------------------------------------------------- |
| [Personal](personal/)                 | Cada persona debe confiar individualmente en el remitente y/o en el dominio.                     |
| [Lista](list/)                        | Necesita poner a disposición una lista actualizada.                                              |
| [Registro](registry/)                 | Necesita cambiar algunas configuraciones en el Registro de Windows.                              |
| [PowerShell](powershell/)             | Cambia dinámicamente algunas configuraciones en el Registro de Windows mediante PowerShell.      |
| Script de Inicio de Sesión            | Cree una forma automatizada de actualizar un archivo local y cambiar el Registro en cada inicio. |
| [Política de Grupo](gpo/)             | Utilice una plantilla administrativa oficial para implementar.                                   |
| [Protección de Exchange Online](eop/) | Utilice la Protección de Exchange Online para implementar.                                       |

<br>

2. **Verifique su lista actual** de **Remitentes Seguros** en Microsoft Outlook.

   Acceda a **Inicio** -> **Correo no deseado** -> **Opciones de correo electrónico no deseado** -> **Remitentes seguros**.

   ![Microsoft Outlook](https://cdn.phishx.io/phishx-docs/images/phishx_settings_docs_safe_senders_list_03.jpg)
