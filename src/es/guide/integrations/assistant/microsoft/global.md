---
title: Instalación Global
tags:
  - Integraciones
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Instalación Global

::: tip Enfoque recomendado
El enfoque recomendado para la implementación de complementos es segmentar en fases, distribuyendo inicialmente a un pequeño grupo de miembros del departamento de TI y, después de evaluar los resultados, continuar con otros departamentos y la adopción completa para todos los usuarios.
:::

## Resumen

## Configuración

1. Acceda al **Centro de administración de Microsoft 365**.

   [Microsoft 365](https://portal.office.com/Adminportal/Home/?#/Settings/IntegratedApps)

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_01.png)

2. Vaya a **Configuración** -> **Aplicaciones integradas**.

3. En **Aplicaciones integradas**, haga clic en **Cargar aplicaciones personalizadas**.

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_02.png)

4. En **Cargar aplicaciones para implementar**, haga clic en **Proporcionar vínculo al archivo de manifiesto**, ingrese la URL de **PhishX Assistant** y haga clic en **Validar**.

   [PhishX Assistant](https://cdn.phishx.io/assistant/microsoft/manifest.prod.xml)

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_03.png)

   Haga clic en **Siguiente**.

5. En **Agregar usuarios**, elija el público que recibirá la aplicación.

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_04.png)

   **Nota**: Recomendamos una implementación por fases.

   Haga clic en **Siguiente**.

6. En **Aceptar solicitudes de permisos**, haga clic en **Siguiente**.

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_05.png)

7. En **Revisar y finalizar la implementación**, haga clic en **Finalizar implementación**.

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_06.png)

8. En **Implementación en curso**, espere a que finalice la implementación y haga clic en **Listo**.

   **Nota**: La replicación para todos los usuarios puede tardar algunas horas.

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_07.png)

9. **Notifique a los usuarios** que una **nueva aplicación** estará disponible en Microsoft Outlook.
