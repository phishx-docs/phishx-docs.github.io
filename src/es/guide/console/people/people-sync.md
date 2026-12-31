---
title: "Sincronización de Directorio (Microsoft y Google)"
tags:
  - Sincronización
  - Microsoft Entra ID
  - Google Workspace
---

# Sincronización de Directorio (Microsoft y Google)

> Conecta Microsoft Entra ID o Google Workspace para mantener usuarios, grupos y áreas sincronizados.

## Qué hace esta página

Configura la sincronización automática con **Microsoft** o **Google** desde **Personas › Sincronización**.

## Video: acción principal paso a paso

::: tip Video paso a paso: Configurar sincronización
El video paso a paso final de esta pantalla se publicará en la Fase 7 (hasta el 15/01/2027).
:::

## Tarea principal: Configurar sincronización

1. Elige **Microsoft** o **Google** y haz clic en **Editar**.
2. Completa el consentimiento, elige grupos y guarda.

## Tareas secundarias

### Revisar errores de sincronización

Consulta [Errores](/es/guide/console/people/people-errors) para cuentas omitidas.

### Leer el estado y el historial de la sincronización

La página muestra el **estado de la sincronización** en palabras (al día, con fallos, por caducar, desconectado), la última y la próxima ejecución y el **historial** de las ejecuciones, sin consultar a Microsoft ni a Google al abrirse. Cuando algo va mal, el bloque **Qué hacer** explica la causa y ofrece la acción que la resuelve; una ejecución que falló abre su explicación en un panel lateral. **Verificar** consulta al proveedor en el momento y guarda la respuesta en el estado.

### Confirmar una eliminación rechazada

Una sincronización que eliminaría a una gran parte de las personas es **rechazada** y no se guarda nada. Revise los números: si la eliminación es esperada, use **Confirmar eliminación** (requiere permiso de escritura; la confirmación queda registrada en la auditoría y vale solo para esa lectura del directorio). Si no lo es, corrija los grupos y dominios en **Editar**.

## Consejos y buenas prácticas

::: tip Consejo
Sincroniza departamentos y responsables para enriquecer los paneles.
:::

## Ver también

- [Listas de Personas e Importación](/es/guide/console/people/people-lists)
- [Equipos de Personas](/es/guide/console/people/people-teams)
- [Errores de Personas e Importación](/es/guide/console/people/people-errors)
