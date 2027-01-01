---
title: "Correos reportados"
tags:
  - Correos reportados
  - Triaje
  - SOC
---

# Correos reportados

> La cola de los correos que las personas reportaron con el botón de Outlook y de Gmail, un caso por mensaje.

## Qué hace esta página

**Correos reportados** es la cola de lo que las personas reportaron con el botón de PhishX en Outlook y en Gmail. Los reportes del mismo mensaje forman un **caso**. Nada se responde solo, y nada de un correo reportado se carga, se ejecuta ni se sigue en la página.

## Video: acción principal paso a paso

::: tip Video paso a paso: leer un correo reportado con seguridad
El video paso a paso final de esta pantalla se publicará en la Fase 7 (hasta el 15/01/2027).
:::

## Tarea principal: leer un correo reportado con seguridad

1. Abra **Cola**: los casos en espera, primero lo que lleva más tiempo.
2. Abra un caso por su asunto.
3. Lea **Verificación de enlaces**: una pista sobre los enlaces del mensaje, con el nivel de cada host y dominio.
4. Lea **Mensaje**: solo el texto. Los destinos están escritos de forma que no pueden pulsarse (`hxxp`, `[.]`).
5. Abra **Aspecto original** solo si necesita el diseño: el servidor escribe el mensaje de nuevo, sin scripts, formularios ni enlaces activos.

## Tareas secundarias

### Vistas

**Cola** tiene los casos nuevos y los que están en análisis. **Maliciosos**, **Spam**, **Seguros** y **Archivados** tienen los cerrados, **Todos** todos los casos. **Simulaciones** lista las simulaciones de PhishX que las personas reportaron: cuentan en su campaña y nunca entran en la cola.

### Filtros

Filtre por asunto, nivel de la verificación de enlaces y período. **Más filtros** añade el remitente, quién reportó, el dominio de quien reportó, adjuntos y "PhishX por los encabezados".

### Asumir, decidir y reabrir

Quien puede modificar (los perfiles de administración) tiene, en el caso:

- **Asumir**: el caso queda en análisis con usted. Otra persona puede asumirlo después, y el historial guarda quién lo tenía. También está en el menú de cada fila de la cola.
- **Veredicto** y **Cerrar el caso**: elija **Malicioso**, **Spam** o **Seguro**, y escriba un comentario para el equipo si lo desea. Active o desactive **Avisar a quien reportó** (y, si el veredicto cambia tras un envío anterior, **Enviar una corrección**). Use **Ver la respuesta** para revisar el texto antes de cerrar: cada persona habilitada de la empresa recibe la respuesta en su idioma, sin enlaces ni fragmentos del correo reportado, con `Responder a` en el correo de reportes de la empresa y el párrafo opcional configurado por la empresa.
- **Mantener «veredicto»**: cuando un caso cerrado se reporta de nuevo, vuelve a la cola y el veredicto anterior no se aplica solo. Compruebe si es el mismo mensaje; la página pregunta antes de mantenerlo y permite avisar solo a quien reportó después.
- **Reabrir**: un caso cerrado o archivado vuelve a quedar en análisis con usted.

Si otra persona modifica el caso mientras usted lo mira, su acción no se aplica: la página dice quién lo modificó y muestra el caso como está. Todo queda en el **Historial**, con quién y cuándo.

### Crear borrador de plantilla de simulación desde el caso

Los perfiles con permiso de escritura pueden usar **Crear plantilla de simulación** en el caso para abrir [Plantillas › Empresa](/es/guide/console/templates/templates-editor-and-ai) con un borrador HTML saneado: todos los enlaces pasan a `%link%`, el objetivo es **Simulación**, no se guarda hasta confirmarlo y funciona incluso sin IA activa.

### Reportes con cuerpos diferentes

Cuando los reportes de un caso no tienen el mismo cuerpo, la página lo dice: lea cada cuerpo antes de decidir.

### Números de la cola, Panel de Triaje y API SIEM

En la parte superior de la cola, cuatro indicadores muestran cuántos casos esperan, cuánto lleva el más antiguo y las medianas de primer vistazo y veredicto. Abre **Ver los números** o el [Panel de Triaje](/es/guide/console/results/results-dashboards-triage) para consultar el historial de 12 meses, p90 de veredicto, top 20 reportadores y exportar `.xlsx` agregado sin PII. Para SIEM, `GET /api/v1/company/events/reports` incluye el resumen del caso de triaje.

### Acciones en masa, similares, combinar y separar

- **Acciones en masa**: seleccione hasta 100 casos en la cola para **Asumir**, **Marcar como**, **Mantener veredicto** o **Combinar**. Cada acción pregunta antes y omite casos modificados por otra persona; los casos reportados de nuevo o con cuerpos diferentes nunca se deciden en masa.
- **Similares y combinar**: en un caso, **Similares** muestra otros casos abiertos con el mismo remitente y asunto o el mismo host crítico. Combinar mueve los reportes al caso más antiguo y queda en el historial.
- **Separar del caso**: en un caso con varios reportes, el botón **Separar del caso** separa ese reporte en un caso nuevo en la cola.

### Reenvío y párrafo personalizado de respuesta

En [Configuración › Perfil de la empresa](/es/guide/console/settings/settings-company-profile), el interruptor **Enviar correo al equipo de seguridad en cada reporte** (activo por defecto) permite desactivar el reenvío, y el campo opcional de **párrafo personalizado de respuesta** (texto plano de hasta 500 caracteres, sin enlaces) añade un aviso final estándar en todas las respuestas y correcciones.

## Consejos y buenas prácticas

::: tip Consejo
"Sin alerta" en la verificación de enlaces no es "seguro": solo dice que ninguna lista conoce los enlaces.
:::

## Ver también

- [Panel de Triaje (Correos Reportados)](/es/guide/console/results/results-dashboards-triage)
- [Resultados del Asistente de Reporte](/es/guide/console/results/results-assistant)
- [Paneles de Resultados](/es/guide/console/results/results-dashboards)
- [Crear y editar plantillas con el Asistente de IA](/es/guide/console/templates/templates-editor-and-ai)
