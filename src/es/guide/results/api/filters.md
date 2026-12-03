---
layout: TableLayout-2-25_75
title: Filtros en la API
tags:
  - Resultados
  - Dashboards
  - Indicadores
  - Informes
  - Eventos
  - Exportar
  - API
---

# Filtros en la API

::: tip Programe una conversación con nuestros especialistas
Para acelerar su integración interna con la API de PhishX, programe una conversación con nuestros especialistas para comprender sus necesidades y recomendarle los mejores informes y acciones.
:::

Cómo filtrar los resultados en la API.

| Filtro    | Descripción                                                                                               |
| :-------- | :-------------------------------------------------------------------------------------------------------- |
| report    | Identificador del informe. El valor predeterminado es **Informe Simplificado** (**report_simple_1**).     |
| date      | Filtro de fecha de las campañas. El valor predeterminado es **1 mes completo** (**C30**).                 |
| objective | Objetivo de la campaña. Puede ser **Simulación** (**simulation**) o **Comunicación** (**communication**). |
| category  | Categoría de la campaña. Puede ser **Oficial** (**official**) o **Validación** (**validation**).          |

## Informe (report)

Se pueden solicitar otros informes mediante la API.

| Identificador                    | Descripción                                                          |
| :------------------------------- | :------------------------------------------------------------------- |
| report_simple_1                  | Informe simplificado de acciones por campaña y persona.              |
| report_simple_1_pre              | Informe preprocesado simplificado de acciones por campaña y persona. |
| report_campaigns                 | Informe con todas las campañas.                                      |
| report_details_1                 | Informe detallado de todos los accesos.                              |
| report_all_stats                 | Informe estadístico con todas las acciones de una persona y campaña. |
| report_multitenancy_isp_complete | Informe detallado con filtros de todos los accesos y proveedores.    |

## Fecha (date)

| Identificador      | Descripción                                                                                                                    |
| :----------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| 20240101\|20241231 | Datos de campañas entre el 01/01/2024 y el 31/12/2024. Se puede utilizar con cualquier fecha en el formato YYYYMMDD\|YYYYMMDD. |
| A0                 | Mes actual                                                                                                                     |
| 30                 | 1 mes                                                                                                                          |
| L30                | Último mes                                                                                                                     |
| C30                | 1 mes completo                                                                                                                 |
| 60                 | 2 meses                                                                                                                        |
| C60                | 2 meses completos                                                                                                              |
| A90                | Trimestre actual                                                                                                               |
| 90                 | 3 meses                                                                                                                        |
| C90                | 3 meses completos                                                                                                              |
| L90                | Último trimestre                                                                                                               |
| 120                | 4 meses                                                                                                                        |
| C120               | 4 meses completos                                                                                                              |
| A180               | Semestre actual                                                                                                                |
| 180                | 6 meses                                                                                                                        |
| C180               | 6 meses completos                                                                                                              |
| L180               | Último semestre                                                                                                                |
| A365               | Año actual                                                                                                                     |
| 365                | 1 año                                                                                                                          |
| C365               | 1 año completo                                                                                                                 |
| L365               | Último año                                                                                                                     |
| 730                | 2 años                                                                                                                         |
| C730               | 2 años completos                                                                                                               |
| 1095               | 3 años                                                                                                                         |
| C1095              | 3 años completos                                                                                                               |
| 1825               | 4 años                                                                                                                         |
| C1825              | 4 años completos                                                                                                               |
| 2190               | 5 años                                                                                                                         |
| C2190              | 5 años completos                                                                                                               |
