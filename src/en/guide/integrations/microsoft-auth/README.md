---
title: Microsoft Authentication
tags:
  - Integrations
  - Authentication
  - Microsoft
  - Azure
  - AD
  - 365
---

# Microsoft Authentication - Azure - Direct Method

## Directly Approve Admin Consent (Microsoft Administrator)

NOTE: Direct method where the **Microsoft Administrator** completes everything in advance.

0. Access your **PhishX** environment. [PhishX](https://phishx.phishx.io/).

   NOTE: Replace **subdomain** with the subdomain of your PhishX environment.

   Try to connect with your Microsoft Administrator account.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_023.png)

   Approve consent on behalf of your **Organization**.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_032.png)

   NOTE: The Microsoft Administrator login will not succeed because, in most cases, the same account is not created on the PhishX Platform. The next PhishX User will log in normally with their Microsoft account, since consent has been approved by the Microsoft Administrator.

# Microsoft Authentication - Azure - Indirect Method

## Configure Consent and Permissions (Microsoft Administrator)

NOTE: Indirect method where the **Microsoft Administrator** waits for the **PhishX User** to request access.

1. Verify whether admin consent is required and whether the user can request it from the administrator through the application.

2. Go to **User consent settings**: [User consent settings](https://portal.azure.com/#view/Microsoft_AAD_IAM/ConsentPoliciesMenuBlade/~/UserSettings).

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_021.png)

   Check and set the best configuration for your environment.

   **Recommended**: Let Microsoft manage your consent settings (Recommended)

   **Restricted**: Do not allow user consent

3. Go to **Admin consent settings**: [Admin consent settings](https://portal.azure.com/#view/Microsoft_AAD_IAM/ConsentPoliciesMenuBlade/~/AdminConsentSettings).

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_022.png)

   Check and set the best configuration for your environment.

   **Recommended**: Users can request admin consent to apps they are unable to consent to.

## Request Consent (PhishX User)

4. Access your **PhishX** environment. [PhishX](https://phishx.phishx.io/).

   NOTE: Replace **subdomain** with the subdomain of your PhishX environment.

   Try to connect with your Microsoft account.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_023.png)

   Send a request to your Microsoft Administrator via the form.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_001.png)

   You will receive a confirmation of your request via browser and email.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_002.png)

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_011.png)

## Approve Consent (Microsoft Administrator)

5. Go to **Admin consent requests**: [Admin consent requests](https://portal.azure.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AccessRequests).

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_003.png)

   Click **PhishX**.

   Click **Review permissions and consent**.

   Follow the **Approval Steps**.

   Notify the **Requesting User**.

   The **Requesting User** will receive a **confirmation email**.

## Access Your PhishX Environment (PhishX User)

6. Wait for **confirmation** from your **Microsoft Administrator** or **email message**.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_012.png)

7. Access your **PhishX** environment. [PhishX](https://phishx.phishx.io/).

   NOTE: Replace **subdomain** with the subdomain of your PhishX environment.

   Connect with your Microsoft account.

   ![Microsoft Auth](https://cdn.phishx.io/phishx-docs/images/microsoft_auth_sso_023.png)

   NOTE: A user registered in PhishX with the same Microsoft email address is required.

# (Optional) Monitor Access (Microsoft Administrator)

8. Go to **Enterprise applications**. [Enterprise applications](https://portal.azure.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AppAppsPreview).
