---
title: Registro
tags:
  - Requisitos
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Registro

## Resumen

1. **Actualice su Registro de Windows** para cargar su archivo local.

## Configuración

1. **Identifique su versión de Microsoft Office** y corrija las entradas para que coincidan con su versión.

   Opcionalmente, si tiene más de una versión, cree configuraciones adicionales.

2. **Cree un archivo de registro** con las nuevas configuraciones.

   Opcionalmente, cambie la ruta local de la Lista de Remitentes Seguros.

```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\SOFTWARE\Policies\Microsoft\Office\16.0\Outlook\Options\Mail]
"JunkMailImportLists"=dword:00000001
"JunkMailSafeSendersFile"="d:\\SafeSenders.txt"
```

![Registro](https://cdn.phishx.io/phishx-docs/images/phishx_settings_docs_safe_senders_list_02.jpg)

3. Establezca esta configuración como predeterminada y aplíquela a **todos los usuarios**.

   Opcionalmente, asegúrese de poder actualizarlo para agregar o revocar cualquier dominio según sea necesario.
