---
title: Estado y alertas de la sincronización
tags:
  - Integraciones
  - Microsoft
  - Google
  - Sincronización
---

# Estado y alertas de la sincronización

PhishX lee el directorio de su empresa (**Microsoft Entra ID** o **Google Workspace**) los sábados, con la frecuencia elegida, y actualiza las listas importadas. Esta página explica qué significa cada estado y cada alerta y qué hacer.

El estado, la última y la próxima ejecución y el historial están en **Personas** y **Sincronización**, en **Microsoft** o **Google**.

## Qué significa cada estado

| Estado              | Qué significa                                                                 | Qué hacer                                                                                                          |
| :------------------ | :---------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------- |
| **Al día**          | La última sincronización se completó.                                         | Nada.                                                                                                              |
| **Por caducar**     | El secreto de la aplicación de Microsoft caduca en 30 días o menos.           | [Renovar el secreto](#renovar-el-secreto-de-la-aplicacion-de-microsoft).                                           |
| **Caducado**        | El secreto de la aplicación de Microsoft caducó. Microsoft rechaza el acceso. | [Renovar el secreto](#renovar-el-secreto-de-la-aplicacion-de-microsoft).                                           |
| **Desconectado**    | Microsoft o Google rechazó el acceso concedido a PhishX.                      | [Conectar de nuevo](#conectar-de-nuevo).                                                                           |
| **Con fallos**      | La última sincronización no se completó, o eliminaría demasiadas personas.    | Leer **Qué hacer** en la página. Si es una eliminación, [revisarla y confirmarla](#confirmar-una-eliminacion).     |
| **Atrasada**        | La fecha prevista pasó y la sincronización no se ejecutó.                     | Hacer clic en **Acciones** y **Verificar**. Si continúa, escribir a [support@phishx.io](mailto:support@phishx.io). |
| **Nunca ejecutada** | El directorio está conectado y todavía no se sincronizó.                      | Hacer clic en **Acciones** e **Importar**, o esperar al próximo sábado.                                            |

Cuando una sincronización falla, las listas importadas siguen como estaban en la última sincronización completada: quien entró en la empresa después no aparece en ellas, y quien salió sigue en ellas.

## Las alertas por correo

::: tip Activación gradual
PhishX activa el envío de las alertas poco a poco. Mientras no esté activo en su entorno, siga el estado en la página de sincronización.
:::

| Alerta                                   | Cuándo se envía                                                                                                   | Qué hacer                                                                |
| :--------------------------------------- | :---------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------- |
| **El secreto caduca en … días**          | 30, 14, 7 y 1 días antes de la fecha y el día en que caducó.                                                      | [Renovar el secreto](#renovar-el-secreto-de-la-aplicacion-de-microsoft). |
| **La sincronización falló**              | Cuando una sincronización programada falla por un motivo que la empresa puede resolver. Se repite tras 4 semanas. | Seguir **Qué hacer** en el correo.                                       |
| **La sincronización eliminaría …**       | Cuando una sincronización se rechazó porque eliminaría demasiadas personas.                                       | [Revisar y confirmar](#confirmar-una-eliminacion).                       |
| **La sincronización volvió a funcionar** | En la primera sincronización completada después de una alerta.                                                    | Nada.                                                                    |

Para elegir quién las recibe, ir a **Personas** y **Sincronización**, hacer clic en **Acciones** y **Editar** y completar **Alertas**:

- **Enviar alertas**: desactivado, nadie recibe correo; la página sigue mostrando el estado.
- **Direcciones de alerta**: direcciones separadas por comas. Vacío, las alertas van a los administradores de la empresa en PhishX.

## Renovar el secreto de la aplicación de Microsoft

1. Acceder a **App registrations** y elegir la **aplicación** conectada a PhishX en: [App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).

2. Acceder a **Certificates & secrets**, hacer clic en **New client secret** y elegir la validez.

3. Copiar el **Value** del nuevo secreto.

   NOTA: Microsoft muestra el **Value** una sola vez. El **Secret ID** no sirve.

4. Acceder al **Asistente de Consentimiento de PhishX** e indicar los mismos datos de la primera conexión, con el nuevo secreto. Los pasos están en [Microsoft Sync - Asistente](../microsoft-sync/helper/).

5. Conceder el **consentimiento** con un administrador de Microsoft.

6. En PhishX, ir a **Personas**, **Sincronización** y **Microsoft**. Hacer clic en **Acciones** y **Verificar**: el estado y la nueva fecha de caducidad se actualizan.

7. (Opcional) Hacer clic en **Acciones** e **Importar** para no esperar al próximo sábado.

Después, el secreto antiguo puede eliminarse de la aplicación.

## Conectar de nuevo

- **Microsoft**: recorrer de nuevo el [Asistente](../microsoft-sync/helper/). Termina con el consentimiento de un administrador de Microsoft.
- **Google**: ir a **Personas**, **Sincronización** y **Google**, hacer clic en **Acciones** y **Autenticar** con una cuenta de administrador de Google Workspace. Los pasos están en [Google Sync - Configuraciones](../google-sync/settings/).

## Confirmar una eliminación

Una sincronización que eliminaría a más del 30 % de las personas importadas se rechaza, en directorios de 20 personas o más. No se escribe nada: no se elimina ni se añade a nadie hasta la decisión de un administrador.

1. Ir a **Personas** y **Sincronización**, en **Microsoft** o **Google**.

2. Revisar los números: cuántas personas había y cuántas se eliminarían.

3. Si la eliminación **es esperada** (un grupo o un dominio salió de la selección, cambió el filtro de licencias), hacer clic en **Confirmar eliminación**.

   Si la eliminación **no es esperada**, hacer clic en **Acciones** y **Editar** y corregir los dominios y grupos. La próxima sincronización lee el directorio de nuevo.

La confirmación exige permiso de escritura, vale solo para esa lectura del directorio y queda registrada en la auditoría con su usuario. Si el directorio se lee de nuevo y los números cambian, la eliminación se rechaza otra vez.
