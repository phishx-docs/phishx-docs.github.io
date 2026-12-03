---
title: Microsoft Autenticación
tags:
  - Integraciones
  - Autenticación
  - Microsoft
  - Azure
  - AD
  - 365
---

# Microsoft Autenticación - Azure - Método Directo

## Aprobar directamente el Consentimiento de Administrador (Administrador de Microsoft)

NOTA: Método directo donde el **Administrador de Microsoft** realiza todo previamente.

0. Acceder a su entorno **PhishX**. [PhishX](https://phishx.phishx.io/).

   NOTA: Reemplazar **subdomain** por el subdominio de su entorno PhishX.

   Intentar conectarse con su cuenta de Administrador de Microsoft.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_023.png)

   Aprobar el consentimiento en nombre de su **Organización**.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_032.png)

   NOTA: El inicio de sesión del Administrador de Microsoft no tendrá éxito porque, en la mayoría de los casos, no existe la misma cuenta creada en la Plataforma PhishX. El próximo Usuario de PhishX iniciará sesión normalmente con su cuenta de Microsoft, ya que el consentimiento fue aprobado por el Administrador de Microsoft.

# Microsoft Autenticación - Azure - Método Indirecto

## Configurar el Consentimiento y Permisos (Administrador de Microsoft)

NOTA: Método indirecto donde el **Administrador de Microsoft** espera a que el **Usuario de PhishX** solicite el acceso.

1. Verificar si el consentimiento del administrador es obligatorio y si el usuario puede solicitarlo al administrador a través de la aplicación.

2. Ir a **Configuración de consentimiento de usuario**: [Configuración de consentimiento de usuario](https://portal.azure.com/#view/Microsoft_AAD_IAM/ConsentPoliciesMenuBlade/~/UserSettings).

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_021.png)

   Verificar y definir la mejor configuración para su entorno.

   **Recomendado**: Dejar que Microsoft administre la configuración de consentimiento (Recomendado)

   **Restringido**: No permitir el consentimiento del usuario

3. Ir a **Configuración de consentimiento de administrador**: [Configuración de consentimiento de administrador](https://portal.azure.com/#view/Microsoft_AAD_IAM/ConsentPoliciesMenuBlade/~/AdminConsentSettings).

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_022.png)

   Verificar y definir la mejor configuración para su entorno.

   **Recomendado**: Los usuarios pueden solicitar el consentimiento de administrador para las aplicaciones que no pueden permitir.

## Solicitar el Consentimiento (Usuario de PhishX)

4. Acceder a su entorno **PhishX**. [PhishX](https://phishx.phishx.io/).

   NOTA: Reemplazar **subdomain** por el subdominio de su entorno PhishX.

   Intentar conectarse con su cuenta de Microsoft.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_023.png)

   Enviar solicitud a su Administrador de Microsoft mediante el formulario.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_001.png)

   Recibirá una confirmación de su solicitud por navegador y correo electrónico.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_002.png)

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_011.png)

## Aprobar el Consentimiento (Administrador de Microsoft)

5. Ir a **Solicitudes de consentimiento de administrador**: [Solicitudes de consentimiento de administrador](https://portal.azure.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AccessRequests).

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_003.png)

   Hacer clic en **PhishX**.

   Hacer clic en **Revisar permisos y consentimiento**.

   Seguir los **Pasos de Aprobación**.

   Informar al **Usuario Solicitante**.

   El **Usuario Solicitante** recibirá un **correo electrónico de confirmación**.

## Acceder a su entorno PhishX (Usuario de PhishX)

6. Esperar la **confirmación** de su **Administrador de Microsoft** o **mensaje de correo electrónico**.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_012.png)

7. Acceder a su entorno **PhishX**. [PhishX](https://phishx.phishx.io/).

   NOTA: Reemplazar **subdomain** por el subdominio de su entorno PhishX.

   Conectarse con su cuenta de Microsoft.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_023.png)

   NOTA: Se requiere un usuario registrado en PhishX con el mismo correo electrónico de Microsoft.

# (Opcional) Supervisar los Accesos (Administrador de Microsoft)

8. Ir a **Aplicaciones empresariales**. [Aplicaciones empresariales](https://portal.azure.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AppAppsPreview).
