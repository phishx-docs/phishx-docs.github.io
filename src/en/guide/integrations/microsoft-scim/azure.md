---
title: Microsoft Entra ID (SCIM) - Azure
tags:
  - Integrations
  - Microsoft
  - Azure
  - Entra ID
  - SCIM
---

# Microsoft Entra ID (SCIM)

## Settings

### Part 1 - Application

1. Access [Microsoft Entra ID](https://entra.microsoft.com/)

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_001.png)

   In the side menu, go to **Enterprise applications**. [Enterprise applications](https://entra.microsoft.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AppAppsPreview)

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_002.png)

   Click **New application**.

   Click **Create your own application**.

   [Reference](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/user-provisioning)

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_004.png)

   Enter the name: **PhishX SCIM V2**.

   Under **What are you looking to do with your application?**, choose **Integrate any other application you don't find in the gallery**.

   In the side menu of the newly created application, click **Provisioning**.

   Click **New configuration**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_006.png)

   Under **Select authentication method**, choose **Bearer authentication**.

   In **Tenant URL**, enter: **<https://api.phishx.io/scim/v2>**

   In **Secret token**, enter your **PhishX API Token**.

   NOTE: To obtain your token, request support from the **Customer Success** team.

   Click **Test connection**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_008.png)

   After a successful test, click **Create**.

### Part 2 - Attribute Mapping

1. Change the **mapping default** in the **Attribute mapping** side menu.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_011.png)

   Look under **Matching precedence** for the value **1** and click **edit**.

   Under **Matching precedence**, choose **2**.

   Click **Apply**.

   Look under **Target Attribute** for the value **externalId** and click **edit**.

   Under **Source attribute (Microsoft Entra ID)**, choose **objectId**

   Check the option **Match objects using this attribute**.

   Under **Matching precedence**, choose **1**.

   Click **Apply**.

   Click **Add New Mapping**.

   Under **Mapping type**, choose **Expression**

   In **Expression**, enter **SingleAppRoleAssignment([appRoleAssignments])**

   In **Default value if null**, enter **PhishX Group User**

   Under **Target attribute (customappsso)**, choose **roles[primary eq "True"].value**

   Under **Apply this mapping**, choose **Always**

   Uncheck the option **Match objects using this attribute**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_023.png)

   Click **Apply**.

   | Source Attribute                              | Target Attribute               | Mapping Type | Matching Precedence |
   | :-------------------------------------------- | :----------------------------- | :----------- | :------------------ |
   | objectId                                      | externalId                     | Direct       | 1                   |
   | userPrincipalName                             | userName                       | Direct       | 2                   |
   | SingleAppRoleAssignment([appRoleAssignments]) | roles[primary eq "True"].value | Expression   |                     |

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_022.png)

   Click **Save**.

### Part 3 - App Roles

1. Go to [App registrations](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade)

   Access **All applications** and choose the application.

   In the side menu, access **App roles**.

   Create the roles in **Create app role**.

   In **Display name**: **PhishX Group Super**

   In **Allowed member types**: **Users/Groups**

   In **Value**: **group_super**

   In **Description**: **Administrative user with full powers in the Business Group.**

   Check **Do you want to enable this app role?**

   Click **Apply**.

   Create the roles in **Create app role**.

   In **Display name**: **PhishX Group User**

   In **Allowed member types**: **Users/Groups**

   In **Value**: **group_user**

   In **Description**: **Read-only user in the Business Group.**

   Check **Do you want to enable this app role?**

   Click **Apply**.

   | Display Name       | Allowed Member Types | Value       | Description                                                 |
   | :----------------- | :------------------- | :---------- | :---------------------------------------------------------- |
   | PhishX Group Super | Users/Groups         | group_super | Administrative user with full powers in the Business Group. |
   | PhishX Group User  | Users/Groups         | group_user  | Read-only user in the Business Group.                       |

   **Optionally**, create the following additional roles.

   | Display Name         | Allowed Member Types | Value         | Description                                                   |
   | :------------------- | :------------------- | :------------ | :------------------------------------------------------------ |
   | PhishX Account Super | Users/Groups         | account_super | Administrative user with full powers only in the main tenant. |
   | PhishX Account User  | Users/Groups         | account_user  | Read-only user only in the main tenant.                       |

   **Note**: Other possible profiles are available in [Authorization](../../users/authorization)

### Part 4 - Assign Users

1. Add the **Users** who will participate in provisioning in the **Users and groups** side menu.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_025.png)

   Click **Add user/group**.

   Select the **users** and the **role**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_024.png)

   Click **Assign**.

2. To **Test provisioning**, access **Provision on demand** in the side menu.

   Select a **test user** and click **Provision**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_013.png)

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_014.png)

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_015.png)

3. Access **Provisioning** in the side menu.

   Under **Provisioning Status**, choose **On**.

   Click **Save**.

   ![Microsoft SCIM](https://cdn.phishx.io/phishx-docs/images/scim_microsoft_026.png)
