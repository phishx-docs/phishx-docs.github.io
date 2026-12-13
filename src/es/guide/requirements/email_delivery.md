---
title: Entrega de Correo Electrónico
tags:
  - Requisitos
  - Correo Electrónico
  - Microsoft
  - Google
---

# Entrega de Correo Electrónico

::: tip Consejo
Actualización: 20261212. PhishX envía correos desde **IPs fijas y exclusivas**. Incluya **todas** las IPs de correo
de la página [IPs](/es/guide/requirements/ips#proveedores-de-correo-electronico) en su configuración, incluidas las dos
nuevas IPs de envío directo.
:::

## Resumen

1. Copie nuestra información:
   - IPs de correo: [IPs](/es/guide/requirements/ips#proveedores-de-correo-electronico)
   - Dominios: [Dominios](/es/guide/requirements/domains)
2. Configure su entorno:
   - **Microsoft 365**: Política de entrega avanzada (recomendado) y Filtro de conexión.
   - **Google Workspace**: Puerta de enlace de entrada (recomendado) y lista de remitentes aprobados.
3. Verifique: envíe una campaña de validación y revise los encabezados del mensaje recibido.

## Cómo envía PhishX

| Destino                                                                                | Cómo llega el mensaje                                                                         | IPs de origen                     |
| :------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------- | :-------------------------------- |
| Envío directo (Microsoft 365 y Google Workspace, cuando está activado para su empresa) | Directo al Microsoft 365 o al Google Workspace de su organización, puerto 25, siempre con TLS | `34.95.160.116` y `34.95.230.108` |
| Proveedor de correo (predeterminado)                                                   | A través de nuestro proveedor de correo, desde IPs exclusivas de PhishX                       | IPs del proveedor de correo       |

La forma de envío se define en la configuración de su empresa en PhishX. Los mensajes de envío directo se firman con **DKIM** del dominio del remitente y están autorizados por el **SPF** de ese dominio (las dos IPs fijas). Las IPs de envío directo son fijas: no cambian cuando se
actualiza nuestra infraestructura.

::: warning Atención
Si su organización permitía las IPs antiguas de envío directo de PhishX (IPs que cambiaban), reemplácelas por las dos
IPs fijas de arriba.
:::

## Microsoft 365

### 1. Política de entrega avanzada (recomendado)

Garantiza que las simulaciones no se filtren, no vayan a cuarentena ni se eliminen (ZAP), y que sus enlaces no se
bloqueen. Un mensaje se reconoce cuando **un dominio** y **una IP de envío** de la política coinciden con los del
mensaje.

1. Abra **Microsoft Defender**: **Correo electrónico y colaboración** -> **Directivas y reglas** ->
   **Directivas de amenazas** -> **Entrega avanzada** -> **Simulación de phishing**.

   [Microsoft Defender](https://security.microsoft.com/advanceddelivery)

2. En **Dominios**, agregue nuestros dominios de remitente [Dominios](/es/guide/requirements/domains#separado-por-lineas)
   y los dominios de la tabla [FQDN - MAIL FROM](/es/guide/requirements/domains#fqdn-mail-from).

3. En **IPs de envío**, agregue **todas** las IPs de correo: [IPs](/es/guide/requirements/ips#proveedores-de-correo-electronico).

4. Haga clic en **Guardar**.

Paso a paso con imágenes: [Política de entrega avanzada](/es/guide/requirements/microsoft-defender/advanced_delivery).

::: tip Límites del portal
El portal acepta hasta **50 dominios** y **10 IPs de envío**. Nuestras IPs de correo caben en ese límite. Las dos listas de dominios suman 50 entradas, el máximo del portal: si
falta espacio, priorice los dominios usados en sus campañas.
:::

Si su política ya existe, agregue las dos IPs de envío directo con PowerShell:

```powershell
Connect-ExchangeOnline
Get-ExoPhishSimOverrideRule | Set-ExoPhishSimOverrideRule -AddSenderIpRanges 34.95.160.116,34.95.230.108
Get-ExoPhishSimOverrideRule | Format-List Domains,SenderIpRanges
```

[Referencia](https://learn.microsoft.com/es-es/defender-office-365/advanced-delivery-policy-configure)

### 2. Filtro de conexión

Agregue **todas** las IPs de correo a la **Lista de IP permitidas** del filtro de conexión predeterminado.

Paso a paso: [Filtro de conexión](/es/guide/requirements/microsoft-365/connection_filter).

### 3. Conector de socio (opcional)

Úselo solo si su organización exige que los remitentes externos se identifiquen por un conector, o que PhishX se trate como organización asociada. Con IPs fijas, el conector puede identificar a PhishX **por
su IP de origen**:

1. **Flujo de correo** -> **Conectores** -> **Agregar un conector**.
2. **Conexión desde**: **Organización asociada**.
3. **Autenticación del correo enviado**: **Por la dirección IP del servidor de envío**, con `34.95.160.116` y
   `34.95.230.108`.
4. **Restricciones de seguridad**: **Rechazar mensajes de correo si no se envían mediante TLS**.

Paso a paso con imágenes: [Conectores](/es/guide/requirements/microsoft-365/connectors).

::: warning Filtrado mejorado para conectores
Active el **Filtrado mejorado** (_Enhanced Filtering_) solo si el registro MX de su dominio **no** apunta a Microsoft
365 (por ejemplo, una puerta de enlace de correo delante de Microsoft 365). No agregue las IPs de PhishX a la lista de
IPs que se omiten.
:::

### 4. Puertas de enlace y firewalls propios

Si hay una puerta de enlace de correo o un firewall con lista de IPs permitidas, agregue también las dos IPs de envío
directo.

## Google Workspace

Use **una** de las dos opciones de abajo para las IPs. Google ignora la lista de correos permitidos para una IP que
también esté en la lista de puertas de enlace de entrada.

### 1. Puerta de enlace de entrada (recomendado)

Con nuestras IPs como puerta de enlace de entrada, Gmail trata esas IPs como parte de su flujo de correo: en lugar de
ellas, evalúa (SPF y spam) la IP anterior registrada en los encabezados `Received` del mensaje. Esta configuración se
aplica a todo el dominio.

1. Abra la **Consola de administración de Google**: **Aplicaciones** -> **Google Workspace** -> **Gmail** ->
   **Spam, phishing y software malicioso**.

   [Spam, phishing y software malicioso](https://admin.google.com/ac/apps/gmail/spam)

2. En **Puerta de enlace de entrada**, haga clic en **Configurar** (o **Editar**).

3. En **IPs de puerta de enlace**, agregue **todas** las IPs de correo: [IPs](/es/guide/requirements/ips#separado-por-lineas).

4. En las opciones:
   - **Rechazar todo el correo que no provenga de las IPs de la puerta de enlace**: déjela **sin marcar**. Si se marca, rechaza el correo de
     **todos** los demás remitentes de su organización.
   - **Detectar automáticamente la IP externa**: manténgala como está hoy en su organización.
   - **Inhabilitar la evaluación de spam de Gmail en el correo de esta puerta de enlace; usar solo el valor del
     encabezado**: déjela **sin marcar**; PhishX no envía un encabezado de puntuación de spam.

5. **Requerir TLS para las conexiones de las puertas de enlace de correo indicadas arriba** es opcional.

6. Haga clic en **Guardar**. El cambio puede tardar hasta 24 horas.

Paso a paso con imágenes: [Puertas de Enlace de Entrada](/es/guide/requirements/google-workspace/inbound_gateway).

[Referencia](https://support.google.com/a/answer/60730)

### 2. Lista de correos permitidos (alternativa)

Úsela en lugar de la puerta de enlace de entrada, no junto con ella: [Correos Permitidos](/es/guide/requirements/google-workspace/e-mail_whitelist).

### 3. Remitentes aprobados

Cree la lista **PhishX** con nuestros dominios y omita los filtros de spam para ella: [Spam](/es/guide/requirements/google-workspace/spam).

## Verificación

Envíe una campaña de validación a un buzón de prueba y abra los encabezados del mensaje recibido.

**Microsoft 365** (Outlook: **Archivo** -> **Propiedades**, o el [Analizador de encabezados](https://mha.azurewebsites.net/)):

- `Authentication-Results`: `dkim=pass` con `header.d=` igual al dominio del remitente.
- `compauth=pass`.
- Con la entrega avanzada configurada, el mensaje llega a la **Bandeja de entrada** y no genera alerta.

**Google Workspace** (Gmail: **Mostrar original**):

- Envío directo: `DKIM: 'PASS'` con el dominio del remitente (el SPF no se evalúa cuando nuestras IPs están en la puerta de enlace de entrada).
- El mensaje llega a la **Bandeja de entrada**, sin el aviso de mensaje sospechoso.

Si algo no funciona, envíe los encabezados completos al equipo de [Customer Success](mailto:cs@phishx.io).
