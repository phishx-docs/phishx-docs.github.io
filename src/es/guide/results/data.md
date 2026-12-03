---
layout: TableLayout-2-25_75
title: Datos Exportados
tags:
  - Resultados
  - Dashboards
  - Indicadores
  - Informes
  - Eventos
  - Exportar
---

# Datos Exportados

::: tip Datos por orden numérico o por objetivo de la acción
En los datos exportados mostramos tanto el objetivo como el orden numérico de la acción. Por ejemplo, data_unique.1 puede ser igual a data_unique.training cuando la primera etapa de la campaña es de tipo capacitación.
:::

Al exportar los datos de la plataforma mediante informes o al integrarlos con la API, los datos se exportarán según las siguientes definiciones. [API](../companies/api)

Nuestra API está documentada en: [Documentación de la API](http://apidocs.phishx.io)

::: details ¿Desea un nuevo informe listo y personalizado?
Converse con el equipo de Customer Success. [Customer Success](mailto:cs@phishx.io)
:::

## Acerca de las acciones

Cada nueva etapa (o acción) alcanzada por el usuario queda registrada.
En la plataforma no existe un orden único; las acciones dependen de las definidas en su campaña.
Por definiciones de gobernanza y cumplimiento, el usuario solo cambia de acción cuando interactúa efectivamente con la campaña, por ejemplo, al hacer clic en botones o enviar información.

Para consultar el detalle de las principales acciones: [Acciones](actions)

## Total vs. Único

| Tipo                                              | Descripción                                                                                                                                                 |
| :------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <b>Total</b> <br> <small>(data.X)</small>         | Útil para saber cuántas veces realizó una persona esa acción. Cálculo Total. Ideal para analizar listas de distribución o múltiples accesos por contacto.   |
| <b>Único</b> <br> <small>(data_unique.X)</small> | Útil para saber si la persona realizó o no la acción. Cálculo Único. Ideal para sumar la cantidad de personas. Es el valor predeterminado de la plataforma. |

## Orden de las Principales Acciones

| Acciones                                                                                            | Totales                    | Únicos                                   |
| :-------------------------------------------------------------------------------------------------- | :------------------------- | :--------------------------------------- |
| <b>Envío</b>                                                                                        | data.sent                  | data_unique.sent                         |
| <b>Apertura</b> <br> <small>(Tradicional)</small>                                                   | data.open_mail             | data_unique.open_mail                    |
| <b>Clic</b> <br> <small>(Conversión o Actividad Principal)</small>                                  | data.1                     | data_unique.1                            |
| <b>Interacción</b> <br> <small>(Apertura o Clic)</small>                                            | data.open_mail <br> data.1 | data_unique.open_mail <br> data_unique.1 |
| <b>Segunda Actividad</b> <br> <small>(Finalizó la Actividad Principal)</small>                      | data.2                     | data_unique.2                            |
| <b>Demás Actividades</b> <br> <small>(...)</small>                                                  | data.X                     | data_unique.X                            |
| <b>Terminó todas las Actividades</b> <br> <small>(y fue redirigido al sitio predeterminado)</small> | data.last                  | data_unique.last                         |

## Principales Métricas

| Métrica                                                                   | Descripción                                                                                                                                                                                                                                                 |
| :------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <b>Interacciones</b> <br> <small>(Aperturas / Envíos)</small>             | Métrica secundaria para medir la tasa de interés / lectura del público objetivo sobre el tema.                                                                                                                                                              |
| <b>Conversiones</b> <br> <small>(Clics / Aperturas)</small>               | Métrica principal para medir la tasa de conversión / clic del público objetivo sobre el tema.                                                                                                                                                               |
| <b>Finalizaciones</b> <br> <small>(Finalizados / Etapa Principal)</small> | Métrica opcional para medir la tasa de finalización de la actividad principal por parte del público objetivo. La actividad principal puede variar en cada campaña. Ejemplos: Terminar la Capacitación, Responder el Cuestionario, Aceptar la Política, etc. |

## Principales Objetivos de las Acciones

| Objetivos             | Totales             | Únicos                     |
| :-------------------- | :------------------ | :------------------------- |
| <b>Capacitación</b>   | data.training       | data_unique.training       |
| <b>Cierre</b>         | data.closure        | data_unique.closure        |
| <b>Simulación Web</b> | data.web_simulation | data_unique.web_simulation |
| <b>Cuestionario</b>   | data.quiz           | data_unique.quiz           |
| <b>Documentación</b>  | data.documentation  | data_unique.documentation  |
| <b>Política</b>       | data.policy         | data_unique.policy         |
| <b>Redirección</b>    | data.redirection    | data_unique.redirection    |

## Principales Ejemplos de Plantillas de Campañas

### Mensaje -> Apertura -> Redirección

| Inicio             | Fin   | Totales                      | Únicos                                     |
| :----------------- | :---- | :--------------------------- | :----------------------------------------- |
| <b>Envío</b>       |       | data.sent                    | data_unique.sent                           |
| <b>Apertura</b>    | Envío | data.interaction             | data_unique.interaction                    |
| <b>Redirección</b> |       | data.1 <br> data.redirection | data_unique.1 <br> data_unique.redirection |

### Mensaje -> Apertura -> Capacitación -> Opinión

| Inicio              | Fin          | Totales                   | Únicos                                  |
| :------------------ | :----------- | :------------------------ | :-------------------------------------- |
| <b>Envío</b>        |              | data.sent                 | data_unique.sent                        |
| <b>Apertura</b>     | Envío        | data.interaction          | data_unique.interaction                 |
| <b>Capacitación</b> | Apertura     | data.1 <br> data.training | data_unique.1 <br> data_unique.training |
| <b>Opinión</b>      | Capacitación | data.2 <br> data.closure  | data_unique.2 <br> data_unique.closure  |
| <b>Última</b>       | Opinión      | data.last                 | data_unique.last                        |

### Mensaje -> Apertura -> Simulación Web -> Capacitación -> Opinión

| Inicio                | Fin            | Totales                         | Únicos                                        |
| :-------------------- | :------------- | :------------------------------ | :-------------------------------------------- |
| <b>Envío</b>          |                | data.sent                       | data_unique.sent                              |
| <b>Apertura</b>       | Envío          | data.interaction                | data_unique.interaction                       |
| <b>Simulación Web</b> | Apertura       | data.1 <br> data.web_simulation | data_unique.1 <br> data_unique.web_simulation |
| <b>Capacitación</b>   | Simulación Web | data.2 <br> data.training       | data_unique.2 <br> data_unique.training       |
| <b>Opinión</b>        | Capacitación   | data.3 <br> data.closure        | data_unique.3 <br> data_unique.closure        |
| <b>Última</b>         | Opinión        | data.last                       | data_unique.last                              |
