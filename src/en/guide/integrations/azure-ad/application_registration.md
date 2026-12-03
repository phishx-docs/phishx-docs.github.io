---
title: App registrations
tags:
  # - Integrations
  - Microsoft
  - Azure
  - AD
---

# App registrations

## Summary

1. Create a new App Registration. [App registrations](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)

2. Copy your **tenant**, **client id**, and **client secret**.

## Settings

1. Access **App registrations**.

   [App registrations](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)

   ![App registrations](https://cdn.phishx.io/phishx-docs/images/azure_ad_03.webp)

2. Click **New registration**.

3. Under **Register an application**:

   In **Name**, enter **PhishX**.

   Under **Supported account types**, select **Accounts in this organizational directory only (... only - Single tenant)**.

   In **Redirect URI (optional)**, enter your **PhishX URL**: **https://my_subdomain.phishx.io/azuread**.

   Click **Register**.

   ![New registration](https://cdn.phishx.io/phishx-docs/images/azure_ad_04.webp)

4. Edit your **PhishX Application**.

   ![PhishX Application](https://cdn.phishx.io/phishx-docs/images/azure_ad_05.webp)

5. Under **Overview**:

   Copy your **Application (client) ID**.

   Copy your **Directory (tenant) ID**.

   ![Overview](https://cdn.phishx.io/phishx-docs/images/azure_ad_06.webp)

6. Under **Branding**:

   In **Name**, enter **PhishX**.

   In **Home page URL**, enter **https://www.phishx.io/**.

   In **Terms of service URL**, enter **https://terms.phishx.io/**.

   In **Privacy statement URL**, enter **https://terms.phishx.io/**.

   Click **Save**.

   ![Branding](https://cdn.phishx.io/phishx-docs/images/azure_ad_07.webp)

7. Under **Authentication**:

   In **Logout URL**, enter your **PhishX URL**: **https://my_subdomain.phishx.io/azuread**.

   Under **Implicit grant**, select **ID tokens**.

   Click **Save**.

   ![Authentication](https://cdn.phishx.io/phishx-docs/images/azure_ad_08.webp)

8. Under **Certificates & secrets**:

   Click **New client secret**.

   ![Certificates & secrets](https://cdn.phishx.io/phishx-docs/images/azure_ad_09.webp)

   In **Description**, enter **PhishX**.

   Under **Expires**, select **In 1 year**.

   Click **Add**.

   ![Certificates & secrets](https://cdn.phishx.io/phishx-docs/images/azure_ad_10.webp)

   Copy your **Client Secret**.

   ![Certificates & secrets](https://cdn.phishx.io/phishx-docs/images/azure_ad_11.webp)

9. Under **Token configuration**:

   Click **Add optional claim**.

   ![Token configuration](https://cdn.phishx.io/phishx-docs/images/azure_ad_12.webp)

   Under **Token type**, select **ID**.

   Under **Claim**, select **email**, **given_name**, **family_name**, **sid**, and **upn**.

   Click **Add**.

   ![Token configuration](https://cdn.phishx.io/phishx-docs/images/azure_ad_13.webp)
