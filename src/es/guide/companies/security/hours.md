---
title: Control de acceso por horario
tags:
  - Empresas
  - Configuración
---

# Control de acceso por horario

::: tip Varias zonas horarias
Cada país o región tiene diversas zonas horarias.<br>
Recomendamos habilitar las horas globales basadas en la hora más temprana y la más tardía dentro de su región para dar soporte a todos sus usuarios.<br>
Si necesita apoyo adicional, comuníquese con [Customer Success](mailto:cs@phishx.io).
:::

Gestionar la disponibilidad de acceso a los contenidos y portales de conocimiento de PhishX según el horario de acceso.

1. En **Seguridad** -> **Control de Acceso por Horario**:

   En **Habilitado**, definir si el módulo estará habilitado.

   En **Global**, definir si solo estará activa la configuración global.

   En **Días**, definir los días específicos.

   En **Horas**, definir las horas específicas. Las horas globales se basan en el horario global **UTC**.

   ![Control de Acceso por Horario](https://cdn.phishx.io/phishx-docs/images/phishx_companies_hours_01.webp)

2. Opcionalmente, agregar configuraciones específicas por zona horaria.

   Agregar una nueva. Hacer clic en **+**.

   En **Zona Horaria**, definir la nueva zona horaria.

   En **Días**, definir los días específicos.

   En **Horas**, definir las horas específicas. Las horas de la zona horaria se basan en el horario de la **zona horaria**.

   ::: details Control por zona horaria
   Si la opción de habilitado global está desmarcada, y existe una política específica para la zona horaria, esta sobrescribe la política global.<br>
   La zona horaria podrá identificarse mediante el acceso público del usuario (IP de origen), cuando esté disponible.
   :::
