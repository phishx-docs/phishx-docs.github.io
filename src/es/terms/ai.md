---
lastUpdated: false
---

# Política de IA

::: tip Resumen

- El uso de IA en la plataforma es **opcional** y puede desactivarse por completo en cada entorno.
- Los datos de las organizaciones clientes **no se utilizan para entrenar modelos** de IA.
- La IA **sugiere**; las personas autorizadas **revisan y deciden**.
- Toda actividad de IA cuenta con un **registro auditable**, disponible para consulta y exportación.

:::

## 1. Visión General y Compromiso

PhishX adopta un enfoque de **Seguridad y Privacidad desde el Diseño** (_Security & Privacy by Design_) en el desarrollo y la puesta a disposición de funciones de Inteligencia Artificial Generativa (IA Generativa) en su plataforma SaaS.

Esta política establece las directrices de gobernanza, protección de datos, limitaciones de uso, auditoría y transparencia sobre cómo se utiliza la IA en la plataforma, con el fin de preservar la confidencialidad y la integridad de los datos de las organizaciones clientes.

Las directrices aquí descritas toman como referencia la Ley General de Protección de Datos de Brasil (LGPD, Ley n.º 13.709/2018), el Reglamento General de Protección de Datos (RGPD), la norma ISO/IEC 42001, el _NIST AI Risk Management Framework_ y el _OWASP Top 10 for LLM Applications_.

## 2. Alcance y Roles

Esta política se aplica a todas las funciones de la plataforma PhishX que utilizan modelos de IA Generativa, en todos los entornos (_tenants_) de las organizaciones clientes.

En el tratamiento de datos personales realizado por estas funciones:

- **Organización cliente:** actúa como **responsable** del tratamiento de los datos y decide si las funciones de IA se utilizarán en su entorno.
- **PhishX:** actúa como **encargada** del tratamiento, tratando los datos conforme a las instrucciones de la organización cliente y al contrato vigente.
- **Proveedores de IA:** actúan como **subencargados**, procesando los datos exclusivamente para ejecutar las solicitudes enviadas por PhishX.

## 3. Proveedores de IA y Modelos

PhishX se integra, mediante API seguras, con proveedores globales de IA que mantienen certificaciones independientes de seguridad (como SOC 2 Tipo II e ISO/IEC 27001) y términos comerciales de protección de datos:

| Proveedor                            | Modelos y servicios                                                                         | Finalidad en la plataforma                                                                                                                                                                                                                                                                                                                                                                                             | Compromisos de datos del proveedor                                                                                                                                                                              |
| ------------------------------------ | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **OpenAI**                           | Modelos de la familia GPT (por ejemplo, GPT-6) y modelos de voz (como Whisper)              | Generación, análisis y traducción de texto; creación y revisión de políticas, guías educativas, comunicados, módulos de capacitación y guiones de video/animación; planificación de campañas, temas y simulaciones dirigidas; análisis ejecutivo de resultados; transcripción de audio                                                                                                                                 | [Privacidad empresarial](https://openai.com/enterprise-privacy/)                                                                                                                                                |
| **Microsoft (Azure OpenAI Service)** | Modelos alojados en el entorno empresarial de Azure                                         | Generación, análisis y traducción de texto                                                                                                                                                                                                                                                                                                                                                                             | [Datos, privacidad y seguridad](https://learn.microsoft.com/legal/cognitive-services/openai/data-privacy)                                                                                                       |
| **Anthropic**                        | Modelos de la familia Claude                                                                | Generación, análisis y traducción de texto; creación, revisión y adaptación de políticas, guías educativas, comunicados, módulos de capacitación y guiones de video/animación; verificación automatizada de calidad visual; planificación de campañas, temas y simulaciones dirigidas; análisis ejecutivo de resultados; análisis de mercado a partir de información pública, con búsqueda en la web y fuentes citadas | [Términos comerciales](https://www.anthropic.com/legal/commercial-terms) y [centro de confianza](https://trust.anthropic.com/)                                                                                  |
| **Google (Vertex AI)**               | Modelos de generación de imágenes Gemini (familia Nano Banana)                              | Generación de ilustraciones, poses de mascota y recursos visuales para videos educativos, guías, capacitaciones y plantillas                                                                                                                                                                                                                                                                                           | [Gobernanza de datos de IA generativa](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance) y [anexo de procesamiento de datos](https://cloud.google.com/terms/data-processing-addendum) |
| **ElevenLabs**                       | Modelos de síntesis de voz (_text-to-speech_) y de reconocimiento de voz (_speech-to-text_) | Narración de videos y animaciones; transcripción de audio y video; generación de subtítulos                                                                                                                                                                                                                                                                                                                            | [Acuerdo de procesamiento de datos](https://elevenlabs.io/dpa) y [centro de cumplimiento](https://compliance.elevenlabs.io/)                                                                                    |
| **Higgsfield**                       | Modelos de generación de imágenes y videos disponibles en su plataforma                     | Generación de imágenes para contenidos de capacitación y plantillas; generación de videos                                                                                                                                                                                                                                                                                                                              | [Términos de servicio](https://higgsfield.ai/terms) y [política de privacidad](https://higgsfield.ai/privacy)                                                                                                   |

Los casos de uso atendidos por estos proveedores se describen en la [sección 8](#_8-casos-de-uso-autorizados-de-ia).

Además de los proveedores de IA anteriores, la renderización de videos educativos, _motion graphics_ y animaciones 3D se ejecuta en la propia infraestructura de PhishX mediante máquinas virtuales GPU efímeras y aisladas en Google Cloud (Estados Unidos — `us-central1` — y Brasil — `southamerica-east1`), sin acceso externo a internet, sin almacenamiento persistente en la máquina virtual y con eliminación automática tras finalizar cada lote (ver [sección 5, punto 7](#_5-proteccion-de-datos-y-garantias-de-no-entrenamiento)).

El modelo utilizado en cada función es definido por PhishX con base en criterios de seguridad, calidad y rendimiento, y queda registrado en la auditoría de cada ejecución (ver [sección 10](#_10-auditoria-y-trazabilidad)).

## 4. Cumplimiento de las Políticas de API de Terceros

### Requisitos de Uso Limitado de Google (_Google Limited Use_)

En cumplimiento de la [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), incluidos los requisitos de Uso Limitado (_Limited Use_), PhishX declara públicamente:

> **Declaración de Cumplimiento de Datos:**
> _"The use and transfer of raw or derived user data received from Google Workspace APIs will adhere to the Google API Services User Data Policy, including the Limited Use requirements."_
>
> **Traducción:** El uso y la transferencia de datos de usuarios, sin procesar o derivados, recibidos de las API de Google Workspace cumplirán con la _Google API Services User Data Policy_, incluidos los requisitos de Uso Limitado.

Los datos obtenidos mediante las API de Google Workspace **no se utilizan para desarrollar, mejorar o entrenar modelos de IA o de aprendizaje automático generalizados**, y a ellos se aplican íntegramente las garantías de la [sección 5](#_5-proteccion-de-datos-y-garantias-de-no-entrenamiento).

## 5. Protección de Datos y Garantías de No Entrenamiento

PhishX aplica las siguientes garantías a todos los datos procesados por funciones de IA:

1. **Sin entrenamiento de modelos:** Ningún dato sin procesar, contexto institucional, dato personal, resultado de campaña o simulación, ni metadato proveniente de las organizaciones clientes se utiliza para entrenar, reentrenar o realizar ajuste fino (_fine-tuning_) de modelos de IA, ya sean de PhishX o de terceros (OpenAI, Microsoft, Anthropic, Google, ElevenLabs, Higgsfield u otros).

2. **Aislamiento entre clientes:** Los datos enviados en una solicitud de IA se utilizan exclusivamente para responder a la solicitud de la organización que la originó, y nunca se comparten con otros clientes ni quedan accesibles para ellos. Las comparativas de mercado (_benchmarking_) que se muestran en la plataforma utilizan únicamente promedios estadísticos agregados y anonimizados, que no permiten identificar organizaciones ni personas.

3. **Minimización de datos:** Cada función envía al proveedor únicamente la información necesaria para ejecutar la tarea solicitada. Las funciones de análisis y planificación utilizan indicadores agregados, sin datos personales. Aun sin identificar personas, estos indicadores se tratan como información confidencial de la organización cliente y reciben todas las garantías de esta sección.

4. **Cifrado:** Todas las llamadas de API a los proveedores de IA están cifradas en tránsito (TLS).

5. **Retención por los proveedores:** Los proveedores procesan los datos únicamente para ejecutar la solicitud. Cuando hay retención, esta es temporal, se limita al plazo previsto en los términos comerciales de cada proveedor y se destina exclusivamente a fines de seguridad y prevención de abusos, sin uso para el entrenamiento de modelos.

6. **Registros en PhishX:** Los _prompts_, las respuestas y los metadatos de cada ejecución se almacenan en el registro de auditoría del entorno de la organización cliente (ver [sección 10](#_10-auditoria-y-trazabilidad)), con el mismo aislamiento, control de acceso y protección aplicados a los demás datos de la plataforma.

7. **Transferencia internacional:** El procesamiento por parte de los proveedores de IA puede realizarse fuera del país de origen de los datos. Del mismo modo, el procesamiento propio de PhishX para la renderización de videos educativos, _motion graphics_ y animaciones 3D puede ejecutarse en máquinas virtuales GPU efímeras y aisladas operadas por PhishX en Google Cloud en Estados Unidos (`us-central1`) o en Brasil (`southamerica-east1`), accediendo únicamente a los archivos de la organización correspondiente mediante URL firmadas de corta duración, en red privada sin acceso externo a internet y con eliminación automática de la máquina al concluir o vencer el plazo de la tarea. En todos estos casos, la transferencia internacional está amparada por las salvaguardas contractuales previstas en la legislación aplicable (LGPD y RGPD).

## 6. Arquitectura de Prompts y Mitigación de Riesgos

Para proteger la plataforma y a sus usuarios contra amenazas conocidas en soluciones de IA, como la inyección de _prompts_ (_prompt injection_), el _jailbreak_, la exfiltración de datos y el envenenamiento de datos (_data poisoning_), PhishX implementa:

- **Prompts cerrados y controlados:** La plataforma no ofrece interfaces de chat abierto a usuarios finales ni a administradores. Las instrucciones de sistema (_system prompts_) están predefinidas en el _backend_ y restringidas al alcance operativo de cada función.

- **Contenido externo tratado como dato:** Los textos introducidos por el usuario y los materiales de referencia (como páginas públicas, archivos PDF, DOCX e imágenes de referencia) se tratan como datos a procesar, y no como instrucciones para el modelo.

- **Validación de entradas y salidas:** El contenido enviado y las respuestas generadas se validan y sanitizan para que solo se devuelva el contenido necesario, lo que previene la filtración de instrucciones de sistema y la exposición indebida de datos.

- **Privilegio mínimo:** Las funciones de IA no ejecutan acciones administrativas de forma autónoma. Toda acción con efecto en el entorno depende de la confirmación de un usuario autorizado (ver [sección 9](#_9-supervision-humana-y-limitaciones)).

- **Gestión segura de credenciales:** Las claves de acceso (_API keys_) de los proveedores de IA se almacenan en bóvedas de secretos cifradas dentro de la infraestructura de PhishX, bajo Control de Acceso Basado en Roles (RBAC), y nunca se exponen al cliente ni al navegador.

- **Sin entrenamiento con datos de clientes:** Como los datos de las organizaciones clientes no se utilizan para entrenar modelos, no existe un vector de envenenamiento de datos de entrenamiento a partir del uso de la plataforma.

## 7. Control del Cliente y Uso Opcional

- **Activación opcional:** El uso de cualquier funcionalidad de IA Generativa en la plataforma PhishX es **totalmente opcional**.

- **Desactivación global:** Las organizaciones clientes tienen autonomía para desactivar todas las funciones de IA en su entorno (_tenant_) mediante la configuración de gobernanza de la plataforma. Con las funciones desactivadas, no se envía ningún dato del entorno a los proveedores de IA, y los informes ejecutivos se generan sin las secciones producidas por IA.

- **Control de acceso:** El uso de las funciones de IA respeta los perfiles y los permisos configurados por la organización cliente en la plataforma.

## 8. Casos de Uso Autorizados de IA

La IA Generativa en PhishX está restringida a la optimización de flujos de trabajo, a la creación de contenido educativo, al apoyo al análisis de resultados y al análisis de mercado:

| Categoría                                   | Ejemplos de uso                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Creación y enriquecimiento de contenido** | Generación de cuestionarios de concientización, módulos de capacitación, comunicados y plantillas de simulación a partir de temas específicos o de materiales de referencia (como páginas públicas, archivos PDF y DOCX).                                                                                        |
| **Políticas de seguridad y documentos**     | Elaboración, revisión y adaptación de políticas internas de seguridad de la información, glosarios y directrices a partir de documentos de la organización (PDF, DOCX o imágenes de hallazgos mediante OCR) y plantillas de diseño del cliente, con revisión humana integral antes de su adopción.               |
| **Guías y cartillas educativas ilustradas** | Creación de guías y cartillas estructuradas de concientización a partir de temas o materiales de referencia, con ajuste de tono, extensión, diseño e ilustraciones opcionales.                                                                                                                                   |
| **Planificación de campañas y temas**       | Sugerencia de campañas, temas y cronogramas para la hoja de ruta (_roadmap_) del programa de concientización, sujeta a la validación de un administrador.                                                                                                                                                        |
| **Planificación de simulaciones dirigidas** | Sugerencia de escenarios de simulación para áreas y perfiles genéricos, predefinidos por la plataforma y comunes a cualquier organización (como Finanzas, RR. HH. y TI), sin uso de datos personales ni de perfiles individuales, sujeta a la validación de un administrador.                                    |
| **Análisis ejecutivo de resultados**        | Lectura analítica de indicadores agregados del programa (como envíos, aperturas, clics y reportes), sin datos personales, y sugerencia de un plan de acción con metas para el próximo ciclo en el Informe Ejecutivo.                                                                                             |
| **Análisis de mercado**                     | Investigación y análisis de información pública sobre empresas y mercados (como sitios web y noticias), con fuentes citadas y sin datos de los entornos de las organizaciones clientes.                                                                                                                          |
| **Generación de imágenes**                  | Creación de ilustraciones, recursos visuales y poses de mascota para videos educativos, guías, capacitaciones y plantillas, a partir de descripciones escritas o elegidas por los administradores de la organización, con verificación automatizada para evitar marcas de terceros, logotipos o personas reales. |
| **Generación y actualización de videos**    | Producción de videos educativos en _motion graphics_, versiones adaptadas para redes sociales (`9:16`, `4:5`, `1:1`) y recreación/actualización de videos existentes a partir de guiones, _storyboards_ y contenidos revisados por la organización, renderizados en la infraestructura GPU aislada de PhishX.    |
| **Animaciones 3D educativas**               | Generación de animaciones 3D interactivas y renderizadas a partir de documentos corporativos o temas de concientización, con revisión de escenas y guiones por parte de la organización antes de su publicación.                                                                                                 |
| **Narración de videos**                     | Generación de locución con voz sintética para videos y animaciones educativas, a partir de guiones revisados por la organización.                                                                                                                                                                                |
| **Transcripción de audio y video**          | Conversión a texto del habla de videos y audios de capacitación.                                                                                                                                                                                                                                                 |
| **Subtitulado**                             | Generación y sincronización automática de subtítulos, incluso en otros idiomas.                                                                                                                                                                                                                                  |
| **Traducción y localización**               | Traducción de módulos de capacitación y localización de mensajes en múltiples idiomas.                                                                                                                                                                                                                           |
| **Optimización textual**                    | Corrección ortográfica, resumen de textos y sugerencias de temas.                                                                                                                                                                                                                                                |

### Usos no permitidos

Las funciones de IA de la plataforma **no** se utilizan para:

- Tomar decisiones exclusivamente automatizadas que produzcan efectos jurídicos o afecten de forma significativa los intereses de las personas, como contratación, desvinculación, sanción disciplinaria o evaluación de desempeño.
- Crear perfiles individuales de colaboradores o dirigir simulaciones a personas específicas con base en análisis de IA.
- Generar contenido de simulación para su uso fuera de programas de concientización autorizados por la organización cliente.
- Entrenar o ajustar modelos de IA con datos de las organizaciones clientes.
- Ofrecer asistentes de chat abierto de uso general.
- Generar imágenes, video o audio que reproduzcan la imagen o la voz de personas reales sin la debida autorización.

## 9. Supervisión Humana y Limitaciones

- **Supervisión humana:** La automatización no ocurre de forma autónoma e irrestricta. La IA presenta sugerencias y contenidos, y un usuario autorizado revisa, valida y toma la decisión final. Por ejemplo, al planificar un programa con campañas y temas, la IA propone opciones y un administrador aprueba, ajusta o descarta la propuesta. Las sugerencias que se muestran en los informes ejecutivos, como análisis, hojas de ruta y escenarios de simulación, tienen carácter de recomendación: ninguna campaña o simulación se crea, programa o envía sin la acción de un usuario autorizado. La generación de la sugerencia y la decisión del usuario quedan registradas para auditoría.

- **Revisión antes de la publicación:** Los contenidos generados por IA (textos, políticas, guías educativas, cuestionarios, traducciones, subtítulos, transcripciones, narraciones, imágenes, videos, animaciones 3D, análisis y recomendaciones) pueden contener imprecisiones y deben ser revisados por la organización antes de ponerse a disposición de colaboradores, de la alta dirección o de terceros.

- **Identificación de contenido generado por IA:** Los contenidos generados por IA se identifican como tales en la plataforma y en los informes ejecutivos exportados, para que cualquier destinatario conozca su origen.

- **Apoyo a la decisión:** Los análisis, las metas y los planes de acción sugeridos por la IA sirven de apoyo a la decisión y no sustituyen la evaluación de la organización.

- **Adecuación de temas y escenarios:** Corresponde a la organización cliente evaluar si los temas y los escenarios de simulación sugeridos son adecuados a su cultura y a sus políticas internas antes de utilizarlos.

- **Derechos de los titulares:** Las solicitudes de los titulares de datos relacionadas con el uso de IA se atienden por los canales indicados en la [sección 12](#_12-contacto-y-gobernanza-de-privacidad), de conformidad con la legislación aplicable.

## 10. Auditoría y Trazabilidad

Todas las actividades de IA en la plataforma cuentan con un registro auditable. Los registros cubren las interacciones de los usuarios, las operaciones ejecutadas y la trazabilidad de las decisiones, e incluyen:

| Categoría                                | Qué se registra                                                                                                                                                                                                |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identidad, acceso y contexto**         | Quién ejecutó la acción, qué actividades y acciones se realizaron, fecha y hora, accesos y consultas a datos corporativos y eventos administrativos.                                                           |
| **Prompts, respuestas y replicabilidad** | _Prompts_ completos, contextos utilizados, respuestas generadas y parámetros necesarios para replicar las consultas y auditar cómo se construyeron los resultados y las sugerencias.                           |
| **Decisión humana**                      | La sugerencia presentada por la IA y la validación o decisión final tomada por el usuario autorizado.                                                                                                          |
| **Telemetría y gobernanza del modelo**   | Modelo utilizado (o perfil de máquina GPU y región, en ejecuciones de renderización de video), nivel de esfuerzo o razonamiento configurado, consumo de _tokens_, tiempo de ejecución y costo estimado en US$. |

**Integridad y acceso a los registros:**

- Los registros son inmutables y están protegidos por un sello criptográfico _hash_ SHA-256 (`record-sha256`), lo que permite verificar su integridad.
- Los registros están disponibles para consulta en la plataforma, para exportación en informes y para acceso mediante API. Consulte [Auditoría](../guide/companies/audit.md) y [Tipos de informes](../guide/results/reports/types.md).
- La información registrada permite reproducir ejecuciones, analizar el comportamiento de los modelos y rastrear las decisiones de extremo a extremo.
- El acceso a los registros está restringido a los usuarios autorizados de la organización cliente, conforme a los perfiles y los permisos configurados en la plataforma.
- Los registros se conservan durante toda la vigencia de la suscripción y del contrato de la organización cliente con la plataforma PhishX. Con cada renovación, el plazo de retención se extiende por el nuevo período contratado.
- El ciclo de vida de la información acompaña al contrato. Tras la finalización sin renovación, todos los datos del entorno (_tenant_) de la organización cliente, incluidos los registros de auditoría, los datos en línea, las copias de seguridad y los demás activos, se eliminan por completo, de conformidad con las buenas prácticas de eliminación segura de datos.

## 11. Gestión de Cambios y Transparencia

PhishX mantiene un proceso continuo de gestión de cambios y de comunicación sobre sus capacidades de IA:

- **Notificaciones anticipadas:** Las actualizaciones que introduzcan nuevas funciones o modifiquen las capacidades de IA se comunican con antelación mediante notas de la versión (_release notes_) y comunicados oficiales.

- **Cambios de proveedores:** La incorporación o la sustitución de proveedores de IA se refleja en esta política y se comunica por los mismos canales.

- **Evaluación de riesgos:** Cualquier cambio estructural o de integración que involucre IA se somete a una evaluación previa de impacto en la privacidad y la seguridad.

- **Revisión de la política:** Esta política se revisa periódicamente y siempre que haya un cambio relevante en las funciones de IA, en los proveedores o en la legislación aplicable.

## 12. Contacto y Gobernanza de Privacidad

Si tiene preguntas, solicitudes o desea obtener más información sobre la gobernanza de IA y la privacidad de datos en PhishX, comuníquese con nuestro Oficial de Protección de Datos (DPO) a través de los canales oficiales de soporte de la plataforma o por el correo electrónico [support@phishx.io](mailto:support@phishx.io).
