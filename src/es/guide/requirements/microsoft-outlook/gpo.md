---
layout: TableLayout-2-25_75
title: Política de Grupo
tags:
  - Requisitos
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Política de Grupo

## Resumen

1. **Configurar** e **implementar** una nueva política de Outlook.

## Configuración

1. **Abra** su **Política de Grupo**.

2. **Importe** la plantilla de Outlook.

   Elija el alcance del usuario.

   ![Microsoft Outlook](https://cdn.phishx.io/phishx-docs/images/phishx_settings_docs_gpo_safe_senders_list_01.jpg)

3. **Configure** su nueva política de Outlook.

| Política                                                                                                                       | Configuración                                                                                                                                                                                                |
| :----------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sobrescribir o anexar lista de importación de correo no deseado                                                                | Categoría: Correo electrónico no deseado<br>Ruta: Microsoft Outlook 2016\Opciones de Outlook\Preferencias\Correo electrónico no deseado<br>Configuración: No configurada (El valor predeterminado es anexar) |
| Especificar la ruta de acceso a la lista de Remitentes seguros                                                                 | Categoría: Correo electrónico no deseado<br>Ruta: Microsoft Outlook 2016\Opciones de Outlook\Preferencias\Correo electrónico no deseado<br>Configuración: Habilitada (Su ruta local)                         |
| Desencadenador para aplicar la configuración de la lista de correo electrónico no deseado                                      | Categoría: Correo electrónico no deseado<br>Ruta: Microsoft Outlook 2016\Opciones de Outlook\Preferencias\Correo electrónico no deseado<br>Configuración: Habilitada                                         |
| Descargar contenido automáticamente para el correo electrónico de personas de las listas de remitentes y destinatarios seguros | Categoría: Configuración de descarga automática de imágenes<br>Ruta: Microsoft Outlook 2016\Seguridad\Configuración de descarga automática de imágenes<br>Configuración: Habilitada                          |

<br>

4. **Pruebe** su política y **distribúyala** en su entorno.
