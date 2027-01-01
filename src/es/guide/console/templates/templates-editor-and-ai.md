---
title: "Crear y editar plantillas con el Asistente de IA"
tags:
  - Plantillas
  - Crear Plantilla
  - Asistente IA
  - Localizar Plantilla
  - Editor
---

# Crear y editar plantillas con el Asistente de IA

> Crea plantillas en el editor visual o HTML y usa el Asistente de IA para redactar, revisar y localizar plantillas a otros idiomas.

## Qué hace esta página

El **Editor de Plantillas** permite crear correos, capacitaciones y páginas con variables dinámicas, imágenes IA y un **Asistente de IA integrado** para redacción y localización.

## Video: acción principal paso a paso

::: tip Video paso a paso: Crear una plantilla desde cero o plantilla base
El video paso a paso final de esta pantalla se publicará en la Fase 7 (hasta el 15/01/2027).
:::

## Tarea principal: Crear una plantilla desde cero o plantilla base

1. Define un **Nombre** único, **Idioma**, **Tipo** y **Objetivo**.
2. Opcionalmente selecciona un **Diseño** o **Plantilla base** y agrega **Etiquetas**.
3. Edita el contenido en el **Editor Visual** o HTML.
4. Valida el resultado y haz clic en **Guardar**.

## Tareas secundarias

### Usar el Asistente de IA para localizar (traducir y adaptar) la plantilla

Haz clic en **Localizar** en la barra del Asistente de IA, elige el idioma de destino, revisa el texto manteniendo las variables y aplícalo al editor.


### Redactar, resumir o corregir ortografía con IA

Haz clic en **Redactar con IA** para generar borradores, títulos o correcciones iterativas.


### Insertar imágenes generadas con IA

Genera o reutiliza imágenes desde [Imágenes (IA)](/es/guide/console/aifeatures/ai-images) directamente en el editor.


### Empezar por un patrón o insertar filas comunes

Una plantilla de correo vacía, de comunicación o de simulación, y una página vacía de simulación web se abren en el **Editor Visual** con **Empiece por un patrón**: los formatos más usados en cada tipo (en una página, con el formulario de acceso), cada uno con una pequeña imagen. Elige uno, o **Empezar en blanco**; el botón **Patrones** de la barra del editor muestra la lista de nuevo y pregunta antes de sustituir una plantilla que ya tiene contenido. En la pestaña **Rows**, **Comunes** ofrece filas listas (encabezado, contenido, pie) para insertar o arrastrar. Las imágenes de ejemplo de un patrón o de un bloque nuevo son recuadros grises: sustitúyelas antes de guardar, o el editor pregunta primero.

### Crear una imagen con IA desde un bloque de imagen

En el **Editor Visual**, seleccione un bloque de imagen y haga clic en **Crear con IA**, debajo de **Browse / Upload Image**. La solicitud **Imagen** se abre para ese bloque: elija **De la plantilla** (el texto de la plantilla indica lo que la imagen debe mostrar; puede añadir algunas palabras) o **De un prompt** (usted describe la imagen) y haga clic en **Generar borrador**. **Usar esta** coloca la imagen en el bloque que la pidió, aunque haya seleccionado otro mientras se generaba. El botón solo aparece donde se permiten imágenes con IA (nunca en un correo de simulación, una simulación web o una redirección), y la plantilla debe estar guardada.


### Dictar párrafos por voz directamente en el editor

Haz clic en **Dictar por voz** (icono de micrófono) en la barra del Editor Visual o HTML, habla hasta 2 minutos y selecciona **Detener y transcribir**. Revisa o edita el texto, alterna entre **Párrafos IA** y **Transcripción original** (las variables como `%nombre%` o `{{name}}` se conservan) y haz clic en **Insertar en el cursor**. Un solo paso de **Deshacer** revierte la inserción y el audio se descarta inmediatamente después de transcribirse.


### Clonar, adquirir o crear borrador desde Correos reportados

Clonar o adquirir precarga el editor sin modificar el original. También puedes abrir un borrador HTML saneado de simulación (con enlaces convertidos a `%link%`) directamente desde un caso en [Correos reportados](/es/guide/console/results/results-triage), incluso sin IA activa.

### Protección frente a comandos abiertos en IA

Los comandos abiertos que intentan alterar instrucciones del sistema se rechazan y toda respuesta de IA se muestra únicamente como texto plano, nunca como etiquetas ejecutables.


## Consejos y buenas prácticas

::: tip Consejo
El Asistente de IA aparece cuando la IA está habilitada en el Perfil de la Empresa.
:::

## Ver también

- [Plantillas de la Empresa](/es/guide/console/templates/templates-account-index)
- [Asistente (Wizard) de Plantillas](/es/guide/console/templates/templates-wizards)
- [Imágenes con IA](/es/guide/console/aifeatures/ai-images)
- [Correos reportados](/es/guide/console/results/results-triage)
- [Campañas (Crear y Gestionar)](/es/guide/console/campaigns/campaigns-campaigns)
