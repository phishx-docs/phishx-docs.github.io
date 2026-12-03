---
title: Filtro de conexión
tags:
  - Requisitos
  - Microsoft
  - Office
  - Defender
---

# Filtro de conexión

::: tip Envíos Directos
El envío mediante Conectores es opcional cuando no es posible configurar las capas tradicionales de seguridad con nuestras IPs y Dominios en sus respectivas listas de permitidos. Algunas funcionalidades pueden no funcionar correctamente debido a limitaciones del envío directo mediante Conectores.
:::

## Resumen

1. Edite la **Política de filtro de conexión (Predeterminada)** en **Políticas y reglas** -> **Políticas de amenazas** -> **Políticas antispam**. Agregue nuestra lista actual de IPs: [IPs](../ips.html#separado-por-lineas)

## Configuración

1. Acceda al **Microsoft Defender** actual.

   [Microsoft Defender](https://security.microsoft.com/antispam)

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_01.png)

2. Edite la **Política de filtro de conexión (Predeterminada)**.

   [Referencia](https://docs.microsoft.com/es-es/microsoft-365/security/office-365-security/configure-the-connection-filter-policy)

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_02.png)

3. Haga clic en **Editar política de filtro de conexión**.

   En **Always allow messages from the following IP addresses or address range:** agregue nuestra lista actual de IPs: [IPs](../ips.html#separado-por-lineas).

   Haga clic en **Guardar**.

   Haga clic en **Cerrar**.

   ![Microsoft Defender](https://cdn.phishx.io/phishx-docs/images/microsoft_defender_03.png)
