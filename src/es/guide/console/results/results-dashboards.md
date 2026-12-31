---
title: "Paneles de Resultados"
tags:
  - Resultados
  - Paneles
  - KPIs
---

# Paneles de Resultados

> Analiza indicadores de simulaciones, capacitación, certificación, evolución, grupo empresarial y riesgo en 17 vistas interactivas con filtros y drill-down.

## Qué hace esta página

**Paneles** consolida métricas de entrega, apertura, clics, envío de datos, reportes de phishing y cumplimiento de capacitación en 17 vistas (`?view=`).

## Video: acción principal paso a paso

::: tip Video paso a paso: Filtrar indicadores y explorar el detalle (drill-down)
El video paso a paso final de esta pantalla se publicará en la Fase 7 (hasta el 15/01/2027).
:::

## Tarea principal: Filtrar indicadores y explorar el detalle (drill-down)

1. Selecciona una vista en el menú bajo **Paneles** (ej.: **Principal**, **Simplificado**, **Certificación** o **Seguridad**).
2. Aplica **Filtros** por período, campaña, equipo o etiquetas.
3. Haz clic sobre cualquier gráfico o métrica para abrir el **drill-down** con los registros detallados.
4. Exporta gráficos o tablas desde el menú de cada panel.

## Tareas secundarias

### Conocer las 17 vistas disponibles

Disponibles: **Principal**, **Personalizado**, **Simplificado**, **Grupo Empresarial** (indicadores procesados consolidados entre las empresas de tu grupo empresarial o socio, filtrados por fecha, objetivo y categoría y agrupables por subdominio o dominio), **Certificación**, **Ciclo**, **Persona**, **Gamificación**, **Benchmarking**, **Evolución**, **Entrega**, **Línea de tiempo**, **Respuestas**, **Dispositivos**, **Ubicaciones**, **Seguridad** y **Riesgo humano**.

### Leer la vista Riesgo humano

**Riesgo humano** muestra cuánto riesgo tiene cada grupo, de 0 a 100: cuanto mayor, más riesgo. Solo cuentan las simulaciones oficiales entregadas a la persona, y las recientes pesan más.

1. Lee las cifras de arriba: personas evaluadas, parte en el **nivel medio o superior**, puntuación media, capacitaciones completadas y el cambio desde el último registro semanal.
2. En **Niveles por grupo**, elige **Departamento**, **Responsable** o **Dominio**. Abre **Números de cada grupo** para ver los mismos datos en una tabla.
3. Abre **Cómo se calcula** para ver las reglas y los límites de cada nivel.
4. Usa **Acciones › Exportar los totales por grupo (.xlsx)** para descargar un archivo sin ninguna persona.

Esta vista no tiene filtro de fecha ni de campaña: la puntuación es la de hoy. No se muestra a ninguna persona. Los niveles de un grupo aparecen a partir de 5 personas evaluadas, y un grupo se suma en **Demás grupos** cuando, comparado con un grupo de otra agrupación, mostraría los números de menos de 5 personas. Un administrador de la empresa activa o desactiva la puntuación en **Configuración › Perfil de la empresa**; mientras está desactivada, no se calcula nada, y lo que estaba guardado se elimina en la próxima actualización de los resultados.

### Personalizar visualmente cualquier panel y guardar en tu cuenta

Haz clic en **Personalizar panel** en el encabezado de cualquier vista analítica para combinar hasta **10 KPIs** de distintos paneles y **KPIs personalizados**, reordenarlos arrastrando la barra superior o con las flechas `←` / `→`, verificar el peso del panel con **Datos procesados** activados por defecto, **Guardar en mi cuenta** para próximas visitas o **Restaurar panel tradicional** cuando quieras volver al diseño original.

### Modelos compartidos y Envíos Ejecutivos Programados (Board Digests)

Haz clic en **Modelos** para explorar, aplicar o clonar diseños verificados publicados por tu empresa, tu Socio/MSSP o PhishX (los supervisores y administradores de Socio pueden publicar nuevos modelos y definirlos como predeterminados sin sobrescribir diseños personales). Desde **Acciones › Envíos programados**, configura resúmenes ejecutivos semanales o mensuales por correo electrónico con instantánea adjunta en **PDF A4**. Además, las vistas **Entrega**, el primer indicador de **Principal** (*Contactos enviados*) y los totales y grupos por período de **Evolución** cuentan con **drill-down** completo (hasta 50.000 registros) y gráfico dinámico Pivot.

### Exportar gráficos y tablas

Cada gráfico permite descarga directa para informes ejecutivos y auditorías.

## Consejos y buenas prácticas

::: tip Consejo
Usa `Ctrl+K` y escribe el nombre de la vista para abrirla al instante.
:::

## Ver también

- [Eventos de Campañas](/es/guide/console/results/results-events)
- [Informes y Exportaciones](/es/guide/console/results/results-reports)
- [Paneles Personalizados](/es/guide/console/results/results-custom-dashboard)
