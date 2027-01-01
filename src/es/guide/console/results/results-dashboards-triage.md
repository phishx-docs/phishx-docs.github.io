---
title: "Panel de Triaje (Correos Reportados)"
tags:
  - Triaje
  - Correos Reportados
  - Paneles
  - SOC
---

# Panel de Triaje (Correos Reportados)

> Supervisa el volumen de correos reportados, tiempo p90 de veredicto, historial de 12 meses, top 20 reportadores, concordancia de enlaces y exportación agregada sin PII.

## Qué hace esta página

**Resultados › Paneles › Triaje** consolida las métricas de la cola de [Correos reportados](/es/guide/console/results/results-triage) para medir volumen de amenazas, velocidad de respuesta y calidad de clasificación durante los últimos 12 meses.

## Video: acción principal paso a paso

::: tip Video paso a paso: Analizar métricas de triaje y exportar resumen
El video paso a paso final de esta pantalla se publicará en la Fase 7 (hasta el 15/01/2027).
:::

## Tarea principal: Analizar métricas de triaje y exportar resumen

1. Selecciona el período (**7d**, **30d**, **90d** o **Todo**) o haz clic en **Actualizar** para recargar las cifras.
2. Revisa las tarjetas superiores: casos totales, abiertos, **Maliciosos**, **Spam**, **Seguros** y tiempo **p90 de veredicto**.
3. Analiza la tabla de **historial de 12 meses**, el **top 20 de reportadores** y la **concordancia entre verificación de enlaces y veredicto**.
4. Usa **Exportar (.xlsx)** (requiere permiso de exportar informes) para descargar totales agregados sin datos personales, o abre directamente la cola en [Correos reportados](/es/guide/console/results/results-triage).

## Tareas secundarias

### Acceso directo a la cola operativa

Usa el enlace directo a [Correos reportados](/es/guide/console/results/results-triage) para asumir casos, aplicar acciones en masa, combinar duplicados o crear un borrador de plantilla de simulación.

### Exportación sin PII e integración SIEM

El archivo `.xlsx` incluye únicamente totales agregados sin PII. Para integraciones SIEM, `GET /api/v1/company/events/reports` incluye el resumen del caso de triaje.

## Consejos y buenas prácticas

::: tip Consejo
Compara el p90 de veredicto entre 7d y 90d para medir mejoras de SLA del equipo de seguridad.
:::

## Ver también

- [Correos reportados](/es/guide/console/results/results-triage)
- [Paneles de Resultados](/es/guide/console/results/results-dashboards)
- [Resultados del Asistente de Reporte](/es/guide/console/results/results-assistant)
- [Perfil de la Empresa](/es/guide/console/settings/settings-company-profile)
