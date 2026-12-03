---
title: Microsoft Sync - Configuración en PhishX
tags:
  - Integraciones
  - Microsoft
  - Azure
  - AD
  - 365
---

# Sincronización de Contactos de Microsoft - Configuración en PhishX

## Configuración

1. Acceder a su entorno **PhishX**. [PhishX](https://phishx.phishx.io/).

   NOTA: Reemplazar **subdomain** por el subdominio de su entorno PhishX.

2. Ir a **Personas** y **Sincronización**.

   Ir a **Microsoft**.

   En caso de que no se haya completado con éxito, la información inicial no estará disponible.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_301.png)

   En caso de que se haya completado con éxito, la información inicial estará disponible.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_302.png)

3. (Opcional) Hacer clic en **Acciones** y **Verificar** para validar su configuración.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_311.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_312.png)

4. Hacer clic en **Acciones** e **Importar** para realizar la sincronización inicial.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_303.png)

   NOTA: La sincronización puede demorar un tiempo según el tamaño del entorno y la cantidad de usuarios, dominios y grupos.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_304.png)

5. Después de la sincronización inicial, hacer clic en **Acciones** y **Editar** para elegir dominios, grupos y frecuencia de sincronización.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_305.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_306.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_307.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_308.png)

6. Hacer clic en **Acciones** y **Actualizar Listas** para generar las listas basadas en la configuración de dominios y grupos.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_314.png)

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_310.png)

   NOTA: La sincronización puede demorar un tiempo según el tamaño del entorno y la cantidad de usuarios, dominios y grupos.

7. Ir a **Personas** y **Listas**.

   Filtrar por nombre: **Microsoft -**

   Visualizar las listas sincronizadas.

   ![Microsoft Sync](https://cdn.phishx.io/phishx-docs/images/microsoft_sync_313.png)

   NOTA: En entornos con múltiples organizaciones, opcionalmente después de seleccionar dominios y grupos, puede eliminar la lista general "Microsoft - All".
