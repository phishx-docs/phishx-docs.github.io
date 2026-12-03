---
title: Microsoft Entra ID (SCIM) - Azure
tags:
  - Integraciones
  - Microsoft
  - Azure
  - Entra ID
  - SCIM
---

# Microsoft Entra ID (SCIM)

## Configuración

### Parte 1 - Aplicación

1. Acceder a [Microsoft Entra ID](https://entra.microsoft.com/)

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_001.png)

   En el menú lateral, ir a **Aplicaciones empresariales**. [Aplicaciones empresariales](https://entra.microsoft.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AppAppsPreview)

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_002.png)

   Hacer clic en **Nueva aplicación**.

   Hacer clic en **Crear su propia aplicación**.

   [Referencia](https://learn.microsoft.com/es-es/entra/identity/app-provisioning/user-provisioning)

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_004.png)

   Ingresar en el nombre: **PhishX SCIM V2**.

   En **¿Qué desea hacer con su aplicación?**, elegir **Integrar cualquier otra aplicación que no encuentre en la galería**.

   En el menú lateral de la aplicación recién creada, hacer clic en **Aprovisionamiento**.

   Hacer clic en **Nueva configuración**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_006.png)

   En **Seleccionar método de autenticación**, elegir **Autenticación de portador**.

   En **URL del inquilino**, ingresar: **<https://api.phishx.io/scim/v2>**

   En **Token secreto**, ingresar su **Token de la API de PhishX**.

   NOTA: Para obtener su token, solicite apoyo al equipo de **Customer Success**.

   Hacer clic en **Probar conectividad**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_008.png)

   Después de una prueba exitosa, hacer clic en **Crear**.

### Parte 2 - Asignación de atributos

1. Cambiar el **patrón de asignación** en el menú lateral **Asignación de atributos**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_011.png)

   Buscar en **Prioridad de coincidencia** el valor **1** y hacer clic en **editar**.

   En **Prioridad de coincidencia**, elegir **2**.

   Hacer clic en **Aplicar**.

   Buscar en **Atributo de destino** el valor **externalId** y hacer clic en **editar**.

   En **Atributo de origen (Microsoft Entra ID)**, elegir **objectId**

   Marcar la opción **Hacer coincidir objetos con este atributo**.

   En **Prioridad de coincidencia**, elegir **1**.

   Hacer clic en **Aplicar**.

   Hacer clic en **Agregar asignación de atributo**.

   En **Tipo de asignación**, elegir **Expresión**

   En **Expresión**, elegir **SingleAppRoleAssignment([appRoleAssignments])**

   En **Valor predeterminado si es nulo**, elegir **PhishX Group User**

   En **Atributo de destino (customappsso)**, elegir **roles[primary eq "True"].value**

   En **Aplicar esta asignación**, elegir **Siempre**

   Desmarcar la opción **Hacer coincidir objetos con este atributo**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_023.png)

   Hacer clic en **Aplicar**.

   | Atributo de Origen                            | Atributo de Destino            | Tipo de Asignación | Prioridad de Coincidencia |
   | :-------------------------------------------- | :----------------------------- | :----------------- | :------------------------ |
   | objectId                                      | externalId                     | Directo            | 1                         |
   | userPrincipalName                             | userName                       | Directo            | 2                         |
   | SingleAppRoleAssignment([appRoleAssignments]) | roles[primary eq "True"].value | Expresión          |                           |

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_022.png)

   Hacer clic en **Guardar**.

### Parte 3 - Roles de aplicación

1. Ir a [Registros de aplicaciones](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade)

   Acceder a **Todas las aplicaciones** y elegir la aplicación.

   En el menú lateral, acceder a **Roles de aplicación**.

   Crear los roles en **Crear rol de aplicación**.

   En **Nombre para mostrar**: **PhishX Group Super**

   En **Tipos de miembro permitidos**: **Usuarios/Grupos**

   En **Valor**: **group_super**

   En **Descripción**: **Usuario administrativo con poderes totales en el Grupo de Negocios.**

   Marcar **¿Desea habilitar este rol de aplicación?**

   Hacer clic en **Aplicar**.

   Crear los roles en **Crear rol de aplicación**.

   En **Nombre para mostrar**: **PhishX Group User**

   En **Tipos de miembro permitidos**: **Usuarios/Grupos**

   En **Valor**: **group_user**

   En **Descripción**: **Usuario de lectura en el Grupo de Negocios.**

   Marcar **¿Desea habilitar este rol de aplicación?**

   Hacer clic en **Aplicar**.

   | Nombre para mostrar | Tipos de miembro permitidos | Valor       | Descripción                                                         |
   | :------------------ | :-------------------------- | :---------- | :------------------------------------------------------------------ |
   | PhishX Group Super  | Usuarios/Grupos             | group_super | Usuario administrativo con poderes totales en el Grupo de Negocios. |
   | PhishX Group User   | Usuarios/Grupos             | group_user  | Usuario de lectura en el Grupo de Negocios.                         |

   **Opcionalmente**, crear los siguientes roles adicionales.

   | Nombre para mostrar  | Tipos de miembro permitidos | Valor         | Descripción                                                                    |
   | :------------------- | :-------------------------- | :------------ | :----------------------------------------------------------------------------- |
   | PhishX Account Super | Usuarios/Grupos             | account_super | Usuario administrativo con poderes totales únicamente en el entorno principal. |
   | PhishX Account User  | Usuarios/Grupos             | account_user  | Usuario de lectura únicamente en el entorno principal.                         |

   **Nota**: Existen otros perfiles posibles en [Autorización](../../users/authorization)

### Parte 4 - Asignar Usuarios

1. Agregar los **Usuarios** que participarán en el aprovisionamiento en el menú lateral **Usuarios y grupos**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_025.png)

   Hacer clic en **Agregar usuario o grupo**.

   Seleccionar los **usuarios** y el **rol**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_024.png)

   Hacer clic en **Asignar**.

2. Para **Probar el aprovisionamiento**, acceder en el menú lateral a **Aprovisionar a petición**.

   Seleccionar un **usuario de prueba** y hacer clic en **Aprovisionar**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_013.png)

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_014.png)

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_015.png)

3. Acceder en el menú lateral a **Aprovisionamiento**.

   En **Estado de aprovisionamiento**, elegir **Activado**.

   Hacer clic en **Guardar**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_026.png)
