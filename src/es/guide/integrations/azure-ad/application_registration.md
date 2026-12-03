---
title: Registros de aplicaciones
tags:
  # - Integraciones
  - Microsoft
  - Azure
  - AD
---

# Registros de aplicaciones

## Resumen

1. Crear un nuevo Registro de Aplicaciones. [Registros de aplicaciones](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)

2. Copiar su **inquilino**, **id. de cliente** y **secreto de cliente**.

## Configuración

1. Acceder a **Registros de aplicaciones**.

   [Registros de aplicaciones](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)

   ![Registros de aplicaciones](https://cdn.phishx.io/phishx-docs/images/azure_ad_03.webp)

2. Hacer clic en **Nuevo registro**.

3. En **Registrar una aplicación**:

   En **Nombre**, ingresar **PhishX**.

   En **Tipos de cuenta admitidos**, seleccionar **Solo cuentas de este directorio organizativo (... solo: inquilino único)**.

   En **URI de redirección (opcional)**, ingresar su **URL de PhishX**: **https://mi_subdominio.phishx.io/azuread**.

   Hacer clic en **Registrar**.

   ![Nuevo registro](https://cdn.phishx.io/phishx-docs/images/azure_ad_04.webp)

4. Editar su **Aplicación PhishX**.

   ![Aplicación PhishX](https://cdn.phishx.io/phishx-docs/images/azure_ad_05.webp)

5. En **Información general**:

   Copiar su **Id. de aplicación (cliente)**.

   Copiar su **Id. de directorio (inquilino)**.

   ![Información general](https://cdn.phishx.io/phishx-docs/images/azure_ad_06.webp)

6. En **Marca**:

   En **Nombre**, ingresar **PhishX**.

   En **URL de la página principal**, ingresar **https://www.phishx.io/**.

   En **URL de los términos de servicio**, ingresar **https://terms.phishx.io/**.

   En **URL de la declaración de privacidad**, ingresar **https://terms.phishx.io/**.

   Hacer clic en **Guardar**.

   ![Marca](https://cdn.phishx.io/phishx-docs/images/azure_ad_07.webp)

7. En **Autenticación**:

   En **URL de cierre de sesión**, ingresar su **URL de PhishX**: **https://mi_subdominio.phishx.io/azuread**.

   En **Concesión implícita**, seleccionar **Tokens de id.**.

   Hacer clic en **Guardar**.

   ![Autenticación](https://cdn.phishx.io/phishx-docs/images/azure_ad_08.webp)

8. En **Certificados y secretos**:

   Hacer clic en **Nuevo secreto de cliente**.

   ![Certificados y secretos](https://cdn.phishx.io/phishx-docs/images/azure_ad_09.webp)

   En **Descripción**, ingresar **PhishX**.

   En **Expira**, seleccionar **En 1 año**.

   Hacer clic en **Agregar**.

   ![Certificados y secretos](https://cdn.phishx.io/phishx-docs/images/azure_ad_10.webp)

   Copiar su **Secreto de cliente**.

   ![Certificados y secretos](https://cdn.phishx.io/phishx-docs/images/azure_ad_11.webp)

9. En **Configuración de token**:

   Hacer clic en **Agregar notificación opcional**.

   ![Configuración de token](https://cdn.phishx.io/phishx-docs/images/azure_ad_12.webp)

   En **Tipo de token**, seleccionar **Id.**.

   En **Notificación**, seleccionar **email**, **given_name**, **family_name**, **sid** y **upn**.

   Hacer clic en **Agregar**.

   ![Configuración de token](https://cdn.phishx.io/phishx-docs/images/azure_ad_13.webp)
