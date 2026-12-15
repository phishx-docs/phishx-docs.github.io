---
layout: TableLayout-2-25_75
title: Exchange Online Protection
tags:
  - Requirements
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Exchange Online Protection

## Summary

1. **Configure** and **deploy** the allowed domains to your online mailboxes.

Updated: 20261125

## Settings

1. **Talk to your internal team** and **choose the best way** to configure your **Safe Senders List** in EOP.

   [Create safe sender lists in EOP](https://docs.microsoft.com/en-us/microsoft-365/security/office-365-security/create-safe-sender-lists-in-office-365?view=o365-worldwide)

   [Configure junk email settings on Exchange Online mailboxes](https://docs.microsoft.com/en-us/microsoft-365/security/office-365-security/configure-junk-email-settings-on-exo-mailboxes?view=o365-worldwide)

   NOTE: We have a sample script that can help. [Script](https://cdn.phishx.io/test/safesenders.txt).

2. **Install** the requirements to run commands via **PowerShell**.

   NOTE: PowerShell needs to be updated.

```powershell
Install-Module -Name ExchangeOnlineManagement -Scope CurrentUser -Force -AllowClobber -AcceptLicense
```

3. **Connect** to Exchange Online.

   Use an administrative user.

```powershell
Set-ExecutionPolicy RemoteSigned
Import-Module ExchangeOnlineManagement
$userAdmin = "USER-ADMIN@DOMAIN"
Connect-ExchangeOnline -UserPrincipalName $userAdmin
(Get-ConnectionInformation).UserPrincipalName
```

3. **Filter** users according to scope and distribution wave.

   To apply to all users.

```powershell
$All = Get-Mailbox -RecipientTypeDetails UserMailbox -ResultSize Unlimited
$AllQty = $All | Measure-Object | Select-Object -ExpandProperty Count
$AllQtyDigits = $AllQty.ToString().Length
$AllQty
```

To apply to a single group of users only.

```powershell
$All = Get-UnifiedGroupLinks -Identity '<GROUP>' -LinkType Members -ResultSize Unlimited
$AllQty = $All | Measure-Object | Select-Object -ExpandProperty Count
$AllQtyDigits = $AllQty.ToString().Length
$AllQty
```

4. **Configure** the domains that users should trust in their **Safe Senders List**.

   Define the **domains** that will be used. [Domains](../domains.html#separated-by-spaces)

   Optionally, add other third-party domains to be trusted via the Safe Senders List.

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

5. **Validate** the domains for a user.

   Use a user who received the new settings.

```powershell
$userTest = "USER-TEST@DOMAIN"
$userDomain = ($userTest.Split('@'))[1]
Set-MailboxJunkEmailConfiguration -Identity $userTest -TrustedSendersAndDomains @{Add=$userDomain}
(Get-MailboxJunkEmailConfiguration -Identity $userTest).TrustedSendersAndDomains | ConvertTo-Json
```

Optionally confirm in the user's Outlook.

In New Outlook, access **Settings** -> **Mail** -> **Junk email** -> **Senders** -> **Domains and senders**.

In Classic Outlook, access **Home** -> **Delete** -> **Junk** -> **Junk E-mail Options** -> **Safe Senders**.

![Microsoft Outlook](https://cdn.phishx.io/phishx-docs/images/phishx_settings_docs_safe_senders_list_03.jpg)
