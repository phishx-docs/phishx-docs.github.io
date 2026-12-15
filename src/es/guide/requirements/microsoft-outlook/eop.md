---
layout: TableLayout-2-25_75
title: Protección de Exchange Online
tags:
  - Requisitos
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Protección de Exchange Online

## Resumen

1. **Configurar** e **implementar** los dominios permitidos en sus buzones en línea.

Actualización: 20261125

## Configuración

1. **Hable con su equipo interno** y **elija la mejor manera** de configurar su **Lista de Remitentes Seguros** en EOP.

   [Crear listas de remitentes seguros en EOP](https://docs.microsoft.com/es-es/microsoft-365/security/office-365-security/create-safe-sender-lists-in-office-365?view=o365-worldwide)

   [Establecer la configuración de correo electrónico no deseado en los buzones de Exchange Online](https://docs.microsoft.com/es-es/microsoft-365/security/office-365-security/configure-junk-email-settings-on-exo-mailboxes?view=o365-worldwide)

   NOTA: Tenemos un script de ejemplo que puede ayudar. [Script](https://cdn.phishx.io/test/safesenders.txt).

2. **Instale** los requisitos para ejecutar los comandos mediante **PowerShell**.

   NOTA: PowerShell debe estar actualizado.

```powershell
Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser -Force -AllowClobber -AcceptLicense
```

3. **Conéctese** a Exchange Online.

   Utilice un usuario administrativo.

```powershell
Set-ExecutionPolicy RemoteSigned
Import-Module ExchangeOnlineManagement
$userAdmin = "USER-ADMIN@DOMAIN"
Connect-ExchangeOnline -UserPrincipalName $userAdmin
(Get-ConnectionInformation).UserPrincipalName
```

3. **Filtre** los usuarios según el alcance y la ola de distribución.

   Para aplicar a todos los usuarios.

```powershell
$All = Get-Mailbox -RecipientTypeDetails UserMailbox -ResultSize Unlimited
$AllQty = $All | Measure-Object | Select-Object -ExpandProperty Count
$AllQtyDigits = $AllQty.ToString().Length
$AllQty
```

Para aplicar solo a un grupo de usuarios.

```powershell
$All = Get-UnifiedGroupLinks -Identity '<GROUP>' -LinkType Members -ResultSize Unlimited
$AllQty = $All | Measure-Object | Select-Object -ExpandProperty Count
$AllQtyDigits = $AllQty.ToString().Length
$AllQty
```

4. **Configure** los dominios en los que los usuarios deben confiar en su **Lista de Remitentes Seguros**.

   Defina los **dominios** que se utilizarán. [Dominios](../domains.html#separado-por-espacios)

   Opcionalmente, agregue otros dominios de terceros para que sean de confianza a través de la Lista de Remitentes Seguros.

```powershell
$safeDomains = @("adode.online","appcentral.info","appstudio.shop","cloudconnect.cfd","dealsnews.club","digitaleducation.digital","dnopbox.space","festivalnews.online","gnaiil.site","infoportal.live","linkdata.live","linkedm.lat","marketonline.one","micnosofi.online","omedriue.site","outiouk.space","payypol.lat","peoplex.io","phishing.com.br","phishx.com","phishx.com.br","phishx.io","privacynow.click","securedevice.site","securityapp.cloud","varejoonline.club","webportal.one")
$safeDomainsQty = $safeDomains | Measure-Object | Select-Object -ExpandProperty Count
$safeDomainsQty

$errorLogFile = ".\JunkEmailConfigErrors.txt"
Clear-Content -Path $errorLogFile -ErrorAction SilentlyContinue
$index = 0
$All | ForEach-Object {
  $index++
  $indexPadded = $index.ToString().PadLeft($AllQtyDigits, '0')
  $mailbox = $_
  $mailboxName = $mailbox.Name
  $mailboxAlias = $mailbox.Alias
  $userDomains = $mailbox.EmailAddresses | ForEach-Object {
    $emailAddress = $_.ToString().Split(':')[-1]
    $emailAddress.Split('@')[-1]
  } | Where-Object { $_ -notlike "SPO_*" } | Sort-Object -Unique
  $filteredSafeDomains = $safeDomains | Where-Object { $userDomains -notcontains $_ }
  $filteredSafeDomainsQty = $filteredSafeDomains | Measure-Object | Select-Object -ExpandProperty Count
  try {
    Set-MailboxJunkEmailConfiguration $mailboxName -TrustedSendersAndDomains @{Add=$filteredSafeDomains} -ErrorAction Stop
    Write-Host "${indexPadded} / ${AllQty}: Successfully updated with ${filteredSafeDomainsQty} domains in junk email configuration for ${mailboxAlias}."
  }
  catch {
    $errorMessage = "${indexPadded} / ${AllQty}: Error processing $mailboxAlias (Domain: $userDomains): $($_.Exception.Message)"
    Write-Host "$errorMessage" -ForegroundColor Red
    $errorMessage | Out-File -FilePath $errorLogFile -Append
  }
}
$errorsQty = Get-Content $errorLogFile | Measure-Object | Select-Object -ExpandProperty Count
Write-Host "Script finished (${AllQty}). Check '$errorLogFile' for any errors (${errorsQty})."
```

5. **Valide** los dominios de un usuario.

   Utilice un usuario que haya recibido la nueva configuración.

```powershell
$userTest = "USER-TEST@DOMAIN"
$userDomain = ($userTest.Split('@'))[1]
Set-MailboxJunkEmailConfiguration -Identity $userTest -TrustedSendersAndDomains @{Add=$userDomain}
(Get-MailboxJunkEmailConfiguration -Identity $userTest).TrustedSendersAndDomains | ConvertTo-Json
```

Opcionalmente, confirme en el Outlook del usuario.

Acceda en el Nuevo Outlook a **Configuración** -> **Correo** -> **Correo no deseado** -> **Remitentes** -> **Dominios y remitentes**.

Acceda en el Outlook Clásico a **Inicio** -> **Eliminar** -> **Correo no deseado** -> **Opciones de correo electrónico no deseado** -> **Remitentes seguros**.

![Microsoft Outlook](https://cdn.phishx.io/phishx-docs/images/phishx_settings_docs_safe_senders_list_03.jpg)
