---
title: Webhook
tags:
  - Integraciones
  - API
  - Auditoría
  - Webhook
---

# Webhook

## Configuración

1. Acceder a la plataforma **PhishX**.

En el menú lateral, acceder a: **Configuración** y **Perfil de la Empresa**.

En el menú interno, acceder a: **Seguridad**.

Expandir **Webhook**.

![Webhook](https://cdn.phishx.io/phishx-docs/images/webhook_001.png)

Habilitar en **Habilitado**.

Definir un **secreto** en **Secreto**.

**Nota**: opcionalmente, podrá validar la integridad de los datos al recibir los eventos.

En **URL**, definir la dirección de su infraestructura que recibirá los eventos vía **POST**.

Habilitar **todas las auditorías** o seleccionar algunas.

| Tópico                       | Descripción                                                                                                                                                           |
| :--------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Auditoría - API              | Captura llamadas realizadas contra las API de la plataforma, mapeando endpoints consumidos, claves utilizadas y estado de las solicitudes.                            |
| Auditoría - Accesos          | Registra intentos y concesiones de acceso a recursos, áreas restringidas y funcionalidades dentro de la plataforma.                                                   |
| Auditoría - Cambios          | Rastrea el ciclo de vida y modificaciones en entidades críticas (creación, edición y eliminación de datos), incluyendo el estado anterior y posterior de los cambios. |
| Auditoría - Inicio de Sesión | Monitorea eventos de autenticación de usuarios, registrando intentos de inicio de sesión exitosos o fallidos, métodos utilizados (MFA/SSO) y contexto de conexión.    |
| Auditoría - Cerrar Sesión    | Notifica el cierre de sesiones activas por iniciativa del usuario, expiración por inactividad o revocación administrativa.                                            |
| Auditoría - Error            | Notifica fallos de procesamiento, errores de ejecución o excepciones operacionales para una clasificación rápida y proactiva de anomalías.                            |

Hacer clic en **Actualizar**.

**Nota**: recomendamos tener ya configurada la infraestructura para recibir los eventos.

## Ejemplo de Eventos

### Encabezado

```json
[
 {"content-type", "application/json"},
 {"user-agent", "PhishX-Webhook-Dispatcher/1.0"},
 {"x-signature",
  "1b179ec6986d4c7e1a65de1c7d6b2fcb47597c3db218a01b20bd07fb1fc32305"},
 {"x-signature-timestamp", "1788994560"}
]
```

### Datos

```json
{
 "data" => [
   {
     "data" => {
       "action" => "index",
       "ip" => nil,
       "path" => "/live/pt/results/dashboards",
       "session_id" => nil,
       "status" => "success",
       "subtype" => "live_view",
       "url" => "http://phishx.phishx.io/live/pt/results/dashboards",
       "user_agent" => nil,
       "user_email" => "pedro.vieira@phishx.io",
       "user_subdomain" => "phishx"
     },
     "id" => 1454687,
     "inserted_at" => "2026-09-09T22:55:46.000000",
     "status" => "success",
     "type" => "access"
   },
    {
     "data" => {
       "ip" => "177.117.240.167",
       "path" => "/live/en/auth/google/callback",
       "session_id" => "A761FBF51851E4DA410CB85727880F05",
       "status" => "success",
       "subtype" => "external",
       "url" => "https://auth.phishx.io/live/en/auth/google/callback",
       "user_agent" => "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36 Edg/152.0.0.0",
       "user_email" => "pedro.vieira@phishx.io",
       "user_subdomain" => "phishx"
     },
     "id" => 1454685,
     "inserted_at" => "2026-09-09T22:55:45.000000",
     "status" => "success",
     "type" => "login"
   }
 ]
}
```

### Verificación Opcional

Opcionalmente, puede verificar la integridad de los datos validando los **datos** con la información de **x-signature** y **x-signature-timestamp**.

En caso de tener interés, nuestro equipo de **Customer Success** puede brindarle apoyo.
