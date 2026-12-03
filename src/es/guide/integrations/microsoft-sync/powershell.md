---
title: Microsoft Sync - PowerShell
tags:
  - Integraciones
  - Microsoft
  - Azure
  - AD
  - 365
---

# Sincronización de Contactos de Microsoft - PowerShell

::: tip Puede descargar o copiar los scripts
Para mayor comodidad, puede descargar los scripts en [Scripts PowerShell](https://cdn.phishx.io/phishx-docs/microsoft_sync.zip), o copiar los comandos y ejecutarlos mediante archivos similares dentro de su entorno.
:::

## Configuración

0. **Descargar los Scripts** en el archivo: [Scripts PowerShell](https://cdn.phishx.io/phishx-docs/microsoft_sync.zip)

1. **Configurar su información** en el archivo **settings.json**.

   Cambiar su subdominio y su dominio principal.

<br>

```
{
"TenantJSONFile": "tenant.json",
"APPJSONFile": "app.json",
"MAINDOMAIN": "mydomain.com",
"SECRETJSONfile": "appsecret.json",
"PhishXSubdomain": "myphishxsubdomain",
"appName": "PhishX-Contacts-Integration-PS-2026",
"appKey": "PhishX-Contacts-Integration-PS-2026",
"appHomePageUrl": "https://www.phishx.io/"
}
```

2. Abrir **Windows PowerShell** como administrador local.

   Permitir **scripts locales en la sesión**.

```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```

![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_401.png)

Ejecutar el **script de instalación**.

```powershell
.\install.ps1
```

NOTA: La instalación de módulos locales puede demorar un tiempo.

![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_402.png)

3. Otorgar el **consentimiento** a través del enlace generado.

   Acceder al enlace: **Admin Consent URL**

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_403.png)

   Acceder al enlace y hacer clic en **Aceptar**.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_008.png)

4. Visualizar la **configuración**.

   Acceder al enlace: **Admin Console URL**

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_403.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_102.png)
