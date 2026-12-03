---
layout: TableLayout-2-25_75
title: Ejemplo y Acciones
tags:
  - Resultados
  - Dashboards
  - Indicadores
  - Informes
  - Eventos
  - Exportar
  - API
---

# Ejemplo y Acciones

## Informe report_simple_1

### Ejemplo de Respuesta

El conjunto de campos puede variar según los parámetros de la llamada a la API.

| Campo                      | Descripción                          |
| :------------------------- | :----------------------------------- |
| action                     | Acción traducida.                    |
| action_group               | Acción fija.                         |
| campaign_category          | Categoría de la Campaña.             |
| campaign_date              | Día de la Campaña.                   |
| campaign_date_year         | Año de la Campaña.                   |
| campaign_date_year_month   | Año y Mes de la Campaña.             |
| campaign_date_year_quarter | Año y Trimestre de la Campaña.       |
| campaign_id                | ID de la Campaña.                    |
| campaign_objective         | Objetivo de la Campaña.              |
| date (America/Sao_Paulo)   | Fecha de la acción con zona horaria. |
| domain                     | Dominio del contacto.                |
| email                      | Correo electrónico del contacto.     |
| qty                        | Cantidad de acciones.                |
| subdomain                  | Subdominio de la organización.       |
| user                       | Otros atributos del contacto.        |

```json
[
  {
    "action": "mensagem aberta",
    "action_group": "message_opened",
    "campaign_category": "official",
    "campaign_date": "2025-06-02",
    "campaign_date_year": "2025",
    "campaign_date_year_month": "2025-06",
    "campaign_date_year_quarter": "2025-Q2",
    "campaign_id": 7425,
    "campaign_name": "Teste Google",
    "campaign_objective": "simulation",
    "date (America/Sao_Paulo)": "2025-06-04 09:27:03",
    "domain": "vieira.net",
    "email": "pedro@vieira.net",
    "qty": 1,
    "subdomain": "phishx",
    "user": {
      "domain": "vieira.net",
      "subdomain": "phishx"
    }
  }
]
```

### Acciones (action_group)

Las acciones no realizadas son virtuales y temporales; hasta el momento actual no se han llevado a cabo.
Algunas acciones pueden ser opcionales o asignarse en el mismo instante. Ejemplo: si no hubo apertura antes del clic, tanto el clic como la apertura se representan en el mismo momento.

| Acción                      | Descripción                 |
| :-------------------------- | :-------------------------- |
| message_delivered           | Mensaje entregado.          |
| message_opened              | Mensaje abierto.            |
| message_clicked             | Mensaje con clic.           |
| message_websimulation_start | Página de datos accedida.   |
| message_websimulation       | Datos capturados.           |
| message_training_start      | Capacitación iniciada.      |
| message_training            | Capacitación finalizada.    |
| message_reported            | Mensaje reportado.          |
| message_replied             | Mensaje respondido.         |
| no_message_opened           | Mensaje no abierto.         |
| no_message_clicked          | Mensaje sin clic.           |
| no_message_websimulation    | Datos no capturados.        |
| no_message_training         | Capacitación no finalizada. |
| no_message_reported         | Mensaje no reportado.       |
| no_message_replied          | Mensaje no respondido.      |

## Informe report_details_1

### Ejemplo de Respuesta

El conjunto de campos puede variar según los parámetros de la llamada a la API.

| Campo                    | Descripción                          |
| :----------------------- | :----------------------------------- |
| action                   | Acción original.                     |
| action_group             | Grupo de la Acción.                  |
| campaign_id              | ID de la Campaña.                    |
| campaign_name            | Nombre de la Campaña.                |
| campaign_category        | Categoría de la Campaña.             |
| campaign_objective       | Objetivo de la Campaña.              |
| date (America/Sao_Paulo) | Fecha de la acción con zona horaria. |
| ip                       | IP del acceso.                       |
| isp                      | Proveedor del acceso.                |
| email                    | Correo electrónico del contacto.     |
| ua                       | User-agent del acceso.               |
| user                     | Otros atributos del contacto.        |

```json
[
  {
    "action": "sent",
    "action_group": "sent",
    "campaign_category": "official",
    "campaign_id": 8439,
    "campaign_name": "Teste 20260810",
    "campaign_objective": "simulation",
    "campaign_type": "email",
    "date (America/Sao_Paulo)": "2026-08-10 17:45:15.000000",
    "ip": null,
    "isp": null,
    "email": "pedro.vieira@phishx.io",
    "ua": null
  },
  {
    "action": "1",
    "action_group": "training",
    "campaign_category": "official",
    "campaign_id": 8439,
    "campaign_name": "Teste 20260810",
    "campaign_objective": "simulation",
    "campaign_type": "email",
    "date (America/Sao_Paulo)": "2026-08-10 17:46:18.000000",
    "ip": "152.245.91.71",
    "isp": "Vivo",
    "email": "pedro.vieira@phishx.io",
    "ua": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/151.0.0.0 Safari/537.36 Edg/151.0.0.0"
  }
]
```

### Acciones (action_group)

Las acciones no realizadas son virtuales y temporales; hasta el momento actual no se han llevado a cabo.
Algunas acciones pueden ser opcionales o asignarse en el mismo instante. Ejemplo: si no hubo apertura antes del clic, tanto el clic como la apertura se representan en el mismo momento.

| Acción                         | Descripción                                                                                                                                                                                                                                                                            |
| :----------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| sent (Envío)                   | Cuando la plataforma efectivamente envió el mensaje. Aparecerá únicamente en los módulos de Eventos, Informes y API.                                                                                                                                                                   |
| open_mail (Apertura)           | Cuando la persona carga el contenido externo de los mensajes, en especial las imágenes. Puede ser automático o manual según la configuración de cada dispositivo y aplicación.                                                                                                         |
| open_attachment (Adjunto)      | Cuando la persona abre el archivo adjunto en campañas especiales que envían un archivo adjunto con el mensaje.                                                                                                                                                                         |
| 1 (Clic)                       | Cuando la persona hace clic en algún enlace del mensaje.                                                                                                                                                                                                                               |
| training (Capacitación)        | Cuando la persona alcanza la etapa de Capacitación según la configuración de la campaña. A todos los efectos, visualizó y leyó la plantilla, sin pasar necesariamente a la siguiente etapa.                                                                                            |
| closure (Cierre)               | Cuando la persona alcanza la etapa de Cierre según la configuración de la campaña. A todos los efectos, visualizó y leyó la plantilla, sin pasar necesariamente a la siguiente etapa.                                                                                                  |
| quiz (Cuestionario)            | Cuando la persona alcanza la etapa de Cuestionario según la configuración de la campaña. A todos los efectos, visualizó y leyó la plantilla, sin pasar necesariamente a la siguiente etapa.                                                                                            |
| websimulation (Simulación Web) | Cuando la persona alcanza la etapa de Simulación Web según la configuración de la campaña. A todos los efectos, visualizó y leyó la plantilla, sin pasar necesariamente a la siguiente etapa.                                                                                          |
| documentation (Documento)      | Cuando la persona alcanza la etapa de Documentos según la configuración de la campaña. A todos los efectos, visualizó y leyó la plantilla, sin pasar necesariamente a la siguiente etapa.                                                                                              |
| redirection (Redirección)      | Cuando la persona es redirigida a otro destino según la configuración de la campaña.                                                                                                                                                                                                   |
| other (Otros)                  | Cuando la persona alcanza la etapa Otros según la configuración de la campaña. A todos los efectos, visualizó y leyó la plantilla, sin pasar necesariamente a la siguiente etapa.                                                                                                      |
| data (Datos)                   | Cuando la persona envía alguna información, como una calificación, comentario, cuestionario o cuando da la aceptación formal a un documento. Esta acción siempre está vinculada a otra etapa, por ejemplo, la etapa 2 (Cierre). En ese ejemplo se registrará como Datos de la Etapa 2. |
| last (Última)                  | Cuando la persona da la última aceptación en la última acción. Esta es una acción dinámica y automática que registra el "término" de todas las acciones. En su caso, cuando la persona hizo clic en "Finalizar" o dio su opinión en el cierre.                                         |
| report (Reporte)               | Cuando la persona utiliza nuestras aplicaciones disponibles en las plataformas Google y Microsoft para reportar un mensaje sospechoso, reenviándolo para el análisis de su equipo. No aplicable en su caso.                                                                            |
