---
title: Global Installation
tags:
  - Integrations
  - Microsoft
  - Office
  - Outlook
  - 365
---

# Global Installation

::: tip Recommended approach
The recommended approach for deploying add-ons is to roll them out in phases, distributing initially to a small group of IT department members and, after evaluating the results, continuing with other departments and full adoption for all users.
:::

## Summary

## Settings

1. Access the **Microsoft 365 Admin Center**.

   [Microsoft 365](https://portal.office.com/Adminportal/Home/?#/Settings/IntegratedApps)

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_01.png)

2. Go to **Settings** -> **Integrated Apps**.

3. In **Integrated Apps**, click **Upload custom apps**.

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_02.png)

4. In **Upload Apps to deploy**, click **Provide link to manifest file**, enter the **PhishX Assistant** URL, and click **Validate**.

   [PhishX Assistant](https://cdn.phishx.io/assistant/microsoft/manifest.prod.xml)

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_03.png)

   Click **Next**.

5. In **Add Users**, choose the audience that will receive the application.

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_04.png)

   **Note**: We recommend a phased deployment.

   Click **Next**.

6. In **Accept permissions requests**, click **Next**.

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_05.png)

7. In **Review and finish deployment**, click **Finish deployment**.

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_06.png)

8. In **Deployment in Progress**, wait for the deployment to complete and click **Done**.

   **Note**: Replication to all users may take a few hours.

   ![Outlook Web](https://cdn.phishx.io/phishx-docs/images/assistant_microsoft_global_07.png)

9. **Notify users** that a **new application** will be made available in Microsoft Outlook.
