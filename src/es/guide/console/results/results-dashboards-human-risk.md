---
title: "Panel de Riesgo Humano"
tags:
  - Riesgo Humano
  - Paneles
  - Privacidad
  - KPI API
---

# Panel de Riesgo Humano

> Supervisa la puntuación de riesgo humano (0 a 100) por Departamento, Responsable o Dominio, consulta personas con auditoría obligatoria, exporta totales y lanza campañas por nivel.

## Qué hace esta página

**Resultados › Paneles › Riesgo humano** muestra cuánto riesgo tiene cada grupo hoy en una escala de 0 a 100 (cuanto mayor, más riesgo). Solo cuentan simulaciones oficiales entregadas a la persona, con mayor peso en eventos recientes y privacidad mínima de 5 personas evaluadas por grupo.

## Video: acción principal paso a paso

::: tip Video paso a paso: Analizar niveles de riesgo por grupo y exportar totales
El video paso a paso final de esta pantalla se publicará en la Fase 7 (hasta el 15/01/2027).
:::

## Tarea principal: Analizar niveles de riesgo por grupo y exportar totales

1. Lee las tarjetas superiores: personas evaluadas, porcentaje en **nivel medio o superior**, puntuación media, capacitaciones completadas y variación desde el último registro semanal.
2. En **Niveles por grupo**, alterna entre **Departamento**, **Responsable** o **Dominio**, y abre **Números de cada grupo** para consultar la tabla.
3. Abre **Cómo se calcula** para revisar las reglas y umbrales de cada nivel.
4. Usa **Acciones › Exportar los totales por grupo (.xlsx)** para descargar todas las agrupaciones sin puntuaciones individuales (las filas por responsable incluyen su nombre o correo).

## Tareas secundarias

### Ver las personas de un nivel y la tarjeta Riesgo en Persona

Por defecto la vista muestra solo grupos. Si un administrador activa **Mostrar la puntuación de cada persona** en [Perfil de la Empresa](/es/guide/console/settings/settings-company-profile), quienes tienen permiso de detalles de paneles pueden:

1. Seleccionar un nivel para abrir el panel lateral de personas de mayor a menor puntuación (**Sin evaluar** no abre lista).
2. Usar **Exportar estas personas (.xlsx)** (hasta 50.000 filas, requiere permiso de exportar informes).
3. Seleccionar una persona para abrir **Paneles › Persona** con la tarjeta **Riesgo**, detallando componentes y simulaciones con peso y gravedad.

Cada consulta y archivo se registra en auditoría antes de mostrarse.

### Enviar campañas a personas de un nivel de riesgo

Usa una [Lista de Resultados](/es/guide/console/people/people-results) de tipo **Nivel de riesgo** (**Riesgo medio y superior** y **Riesgo alto y superior** se crean automáticamente la primera vez). La lista se recalcula en el envío y se vacía de inmediato si se desactiva la vista por persona.

### Privacidad, API KPI y My PhishX

- **Privacidad (k ≥ 5):** los niveles aparecen desde 5 personas evaluadas y los grupos menores se agrupan en **Demás grupos**.
- **API KPI:** `GET /api/v1/kpi/human_risk_1` (`:export_reports`) devuelve solo totales de empresa, grupos y tendencia, nunca individuos.
- **My PhishX:** en [Perfil de la Empresa](/es/guide/console/settings/settings-company-profile), **Mostrar a cada persona su propia puntuación en My PhishX** (desactivado por defecto) permite ver solo el propio nivel sin nombres de campañas ni listado de simulaciones de los últimos 30 días.

## Consejos y buenas prácticas

::: tip Consejo
Esta vista no usa filtro de fecha ni campaña: siempre muestra la fotografía actual del riesgo humano.
:::

## Ver también

- [Paneles de Resultados](/es/guide/console/results/results-dashboards)
- [Listas de Resultados](/es/guide/console/people/people-results)
- [Informes Humanos Ejecutivos](/es/guide/console/results/results-human-reports)
- [Perfil de la Empresa](/es/guide/console/settings/settings-company-profile)
