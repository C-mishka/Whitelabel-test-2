---
title: Pre-Onboarding for Azure Enterprise Agreements (EA)
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: how-to-onboard-an-azure-enrollment-ea-subscriptions
      title: How to Onboard an Azure Enrollment (EA) Subscription
category:
  uri: Settings
---
# Introduction

This user guide will explain how to perform the pre-onboarding steps required for onboarding an Azure Enterprise Agreement (EA) Subscription into the platform.

> 📘 Note:
>
> * If the Azure subscription's value is $0, this will not be displayed under the Azure EA Parent Account in the platform for onboarding. However, this will start listing after the cost data is available in the subscription.
> * This kind of account is used for Billing Purposes only. No resources will be associated.

# Pre-Onboarding

There are certain prerequisites that need to be set up in your Azure Subscription before it can be onboarded into Test Customer 1.

The platform uses the Daemon Application scenario with Client Credentials flow for OAuth2.0 flow and grant type as depicted [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/authentication-flows-app-scenarios). Client Credential flow requires a valid Application registration to be created for a specific Azure subscription to successfully allow access to the required Azure resources.

There are two authentication options available to onboard an Azure EA account to the platform, with two options to choose from:

1. Application Method
2. API Key Method

# Pre-requisites for Application Method of Onboarding

* Azure **Enterprise Administrator** role is required to run the below script.
* The resource provider **Microsoft.CostManagementExports** should be registered in the subscription level **(it is part of the script in step 1)**.
* We need to assign the **Storage Blob Data Reader** role to the service principal at either the **storage account level** or the **container level** (_Assessment Only_). Container-level assignment is recommended as it follows the principle of least privilege. See [Step 1b: Assign Storage Access to the App](https://docs.corestack.io/v5.4/docs/pre-onboarding-for-azure-enterprise-agreements-ea#step-1b-assign-storage-access-to-the-app) for details.
* The basic storage account is required with standard (**locally-redundant storage - LRS**) configuration to store the exported cost data under the same tenant subscription.
* Run the script in the billing scope level to export the last three months cost and daily month-to-date cost **(script available in step 1)**.

# Application Method

To onboard your Azure Enrollment subscriptions into the platform, the following values must be generated/copied from your Azure console and configured in the platform:

1. Tenant ID
2. Application ID
3. Application Secret

As you retrieve each of these values, keep them ready in a notepad to be able to copy and paste into the platform during the onboarding steps.

## Step 1: Fetch Storage Account and Report Path

A data export must be created to export cost data of the subscription. To configure the data export and retrieve its storage account and report path information, perform the following steps:

1. Login to the Azure portal: [https://portal.azure.com/](https://portal.azure.com/)

2. Open the **CloudShell** on the top.

<Image align="center" border={true} src="https://files.readme.io/006dacd-z1.png" className="border" />

3. Run the below script to create required cost exports automatically. Some of the fields are explained below:

   > 📘 Note:
   >
   > * The script will create a new export along with the new storage blob container and directory. It will also create an export for the last three months and store it in a storage blob container for each and every month and month-to-date costs.
   > * The below script will take 15 - 20 minutes to complete the cost export. Meanwhile, proceed with "Step 2: Fetch Storage Account and Report Path".

   To run the below script, we need to set the subscription where the storage account is hosted. Please run the following commands:  
   (a) _az account show_  
   (b) _az account set --subscription\<Subscription_name>_  
   (c) _az account show_

<Image align="center" border={true} src="https://files.readme.io/36be948-MicrosoftTeams-image_9.png" className="border" />

Ensure that the right subscription is selected.

(d) _Set-AzContext -Subscription 'xxxxxx-xxxxx-xxxx-xxxx-xxxxxxxxxx'_ (subscription ID or subscription name)

* _**\{billingAccountId}**_ = Azure EA Enrollment ID
* _**\{subscription_id}**_ = Subscription ID of where the storage account was created.
* _**\{storageAccount_name}**_ = Name of the storage account that is created for cost export.
* _**\{resourcegroup_name}**_ = Mention the resource group name where the storage account is created.
* _**\{TimePeriodFrom}**_ = Mention the start date of the previous three month to export (for example, February '2023-02-01T00:00:00Z').
* _**\{TimePeriodTo}**_ = Mention the end date of previous three month to export (for example, February '2023-02-28T00:00:00Z').
* _**\{RecurrencePeriodFrom}**_ = This date cannot be a past date. The date format is: _'2023-07-20T00:00:00Z'_
* _**\{RecurrencePeriodTo}**_ = This is a constant value - _'2028-12-31T00:00:00Z'_

```
Register-AzResourceProvider -ProviderNamespace Microsoft.CostManagementExports
Start-Sleep -Seconds 100
Install-Module Az.CostManagement
Start-Sleep -Seconds 90
$Params = @{
  Name = 'cscostexport'
  DefinitionType = 'ActualCost'
  Scope = 'providers/Microsoft.Billing/billingAccounts/{billingAccountId}'
  DestinationResourceId = '/subscriptions/{subscription_id}/resourceGroups/{resourcegroup_name}/providers/Microsoft.Storage/storageAccounts/{storageAccount_name}'
  DestinationContainer = 'cscostcontainer'
  DefinitionTimeframe = 'Custom'
  TimePeriodFrom = '2023-02-01T00:00:00Z'
  TimePeriodTo = '2023-02-28T00:00:00Z'
  DestinationRootFolderPath = 'csdirectory'
  Format = 'Csv'
}
New-AzCostManagementExport @Params
Invoke-AzCostManagementExecuteExport -ExportName cscostexport -Scope 'providers/Microsoft.Billing/billingAccounts/{billingAccountId}'
Start-Sleep -Seconds 120
$Params = @{
  Name = 'cscostexport'
  DefinitionType = 'ActualCost'
  Scope = 'providers/Microsoft.Billing/billingAccounts/{billingAccountId}'
  DestinationResourceId = '/subscriptions/{subscription_id}/resourceGroups/{resourcegroup_name}/providers/Microsoft.Storage/storageAccounts/{storageAccount_name}'
  DestinationContainer = 'cscostcontainer'
  DefinitionTimeframe = 'Custom'
  TimePeriodFrom = '2023-03-01T00:00:00Z'
  TimePeriodTo = '2023-03-31T00:00:00Z'
  DestinationRootFolderPath = 'csdirectory'
  Format = 'Csv'
}
New-AzCostManagementExport @Params
Invoke-AzCostManagementExecuteExport -ExportName cscostexport  -Scope 'providers/Microsoft.Billing/billingAccounts/{billingAccountId}'
Start-Sleep -Seconds 120
$Params = @{
  Name = 'cscostexport'
  DefinitionType = 'ActualCost'
  Scope = 'providers/Microsoft.Billing/billingAccounts/{billingAccountId}'
  DestinationResourceId = '/subscriptions/{subscription_id}/resourceGroups/{resourcegroup_name}/providers/Microsoft.Storage/storageAccounts/{storageAccount_name}'
  DestinationContainer = 'cscostcontainer'
  DefinitionTimeframe = 'Custom'
  TimePeriodFrom = '2023-04-01T00:00:00Z'
  TimePeriodTo = '2023-04-30T00:00:00Z'
  DestinationRootFolderPath = 'csdirectory'
  Format = 'Csv'
}
New-AzCostManagementExport @Params
Invoke-AzCostManagementExecuteExport -ExportName cscostexport  -Scope 'providers/Microsoft.Billing/billingAccounts/{billingAccountId}'
Start-Sleep -Seconds 120
$Params = @{
  Name = 'cscostexport'
  DefinitionType = 'ActualCost'
  Scope = 'providers/Microsoft.Billing/billingAccounts/{billingAccountId}'
  DestinationResourceId = '/subscriptions/{subscription_id}/resourceGroups/{resourcegroup_name}/providers/Microsoft.Storage/storageAccounts/{storageAccount_name}'
  DestinationContainer = 'cscostcontainer'
  DefinitionTimeframe = 'MonthToDate'
  ScheduleRecurrence = 'Daily'
  RecurrencePeriodFrom = '2023-07-20T00:00:00Z'
  RecurrencePeriodTo = '2028-12-31T00:00:00Z'
  ScheduleStatus = 'Active'
  DestinationRootFolderPath = 'csdirectory'
  Format = 'Csv'
}
New-AzCostManagementExport @Params
Invoke-AzCostManagementExecuteExport -ExportName cscostexport -Scope 'providers/Microsoft.Billing/billingAccounts/{billingAccountId}'
Start-Sleep -Seconds 10
Exit
```

4. In the search bar at the top of the screen, search for **Cost Management + Billing**.

<Image align="center" border={true} src="https://files.readme.io/7804e39-z2.png" className="border" />

5. In the **Billing scopes** field, ensure that the required enrollment account is selected.

<Image align="center" border={true} src="https://files.readme.io/dc64a39-z3.png" className="border" />

6. Select **Settings > Exports** and select the export that is created using the above script. For example, **cscostexport**.

<Image align="center" border={true} src="https://files.readme.io/65da2de-z4.png" className="border" />

7. Verify the exports execution run history; count should be 4.

<Image align="center" border={true} src="https://files.readme.io/ee52d43-z5.png" className="border" />

8. Select the storage account used for _**cscostexport**_.
9. Copy the values from the **Export name, Storage account, Container**, and **Directory** fields that were used while creating the data export.

* The Storage account name will be used in the **Storage Account** field in the platform.
* The Export name, Container, and Directory values will be used for the **Report Path** field in the platform. The **Report Path** must be entered in this format: `<container name>/<directory path>/<export name>`

Copy all the details from the above step in a safe location and provide them while onboarding your Azure Subscription account in the platform.

<Image align="center" border={true} src="https://files.readme.io/be0d756-z6.png" className="border" />

> 📘 Note:
>
> The last three months export and daily export data will be available for reference.
>
> For example: in the location _costexport/costdataexport/cscostexport_.

## Step 1b: Assign Storage Access to the App

Test Customer 1 requires read access to the Azure Blob Storage container where cost export files are stored. Starting with release **2504.1**, you can grant this access at either the **storage account level** or the **container level**. Container-level access is recommended because it limits the app's permissions to only what is needed for cost data ingestion.

### Option A: Container-Level Access (Recommended)

1. In the Azure Portal, navigate to **Storage accounts** and select the storage account used for cost exports (for example, the account referenced in Step 1).
2. In the left menu, select **Containers** and select the container used for cost exports (for example, `cscostcontainer`).
3. Click **Access Control (IAM)**.
4. Click **+ Add** and select **Add role assignment**.
5. In the **Role** tab, search for and select **Storage Blob Data Reader**, then click **Next**.
6. In the **Members** tab, ensure **User, group, or service principal** is selected in the **Assign access to** field.
7. Click **+ Select members**, search for and select the app registered in Step 2 (for example, `Test Customer 1.App`), then click **Select**.
8. Click **Review + assign** to complete the role assignment.

<Callout icon="📘" theme="info">
  **Note:** When using container-level access, ensure that the container name entered during onboarding matches exactly the container where the role has been assigned.
</Callout>

### Option B: Storage Account–Level Access

If your organization's policies require access to be granted at the storage account level, assign the **Storage Blob Data Reader** role to the app at the storage account level instead of the container level. Follow the same steps above, but navigate to **Storage accounts > [your storage account] > Access Control (IAM)** instead of drilling into a specific container.

Test Customer 1 will process the cost file successfully regardless of which level the role has been assigned to.

## Step 2: Fetch Application ID and Tenant ID

1. In the Azure Portal, navigate to **Azure Active Directory > App registrations > New registration**. The **Register an application** screen appears.

<Image align="center" border={true} src="https://files.readme.io/ce6c53c-c1.png" className="border" />

2. On the left pane, click **App registration** and click **+ New registration**.

<Image align="center" border={true} src="https://files.readme.io/5a330e4-small-b2.png" className="border" />

3. In the **Name** box, type a name for the application, for example, _Test Customer 1.App_.

<Image align="center" border={true} src="https://files.readme.io/af61200-small-b3.png" className="border" />

The other fields can be left with the default options.

* The value of the **Supported account types** field can be **Single Tenant**.
* The value of the **Redirect URI** field can be **blank**.

4. Click **Register**.

The application will be registered, and the **Application (client) ID** and **Directory (tenant) ID** will be displayed on the **Overview** screen. Copy the **Application ID** and the **Tenant ID** and paste the details in a notepad.

<Image align="center" border={true} src="https://files.readme.io/5da5758-small-b4.png" className="border" />

## Step 3: Fetch Application Secret

The **Application Secret** is the password or key that you need to provide for the specific app that was just created.

1. On the **Overview** screen, click **Certificates & secrets**.
2. Click **+ New client secret**.
3. Provide a description and expiry duration for the secret. You can leave the duration with the default value of 1 year. You can revoke this anytime later, if required.
4. Click **Add**. The **Client secret** will be created and displayed.

<Image align="center" border={true} src="https://files.readme.io/c6eaffe-small-b5.png" className="border" />

> 📘 Note:
>
> Ensure that you copy this secret value and paste it in a notepad, since you cannot retrieve this later.

<Image align="center" border={true} src="https://files.readme.io/a1c341a-small-b6.png" className="border" />

## Step 4: IAM Access for App

The app that is created in **Step 1** must have the required access within the subscription. To provide that access, follow the below steps:

1. In the Azure Portal, navigate to **Subscriptions** .

2. Select the **Subscription** that will be used for onboarding into the platform. The **Overview** screen appears.

3. Click **Access Control (IAM)**.

4. Click **+ Add** and then click to select **Add role assignment**. The **Add role** **assignment** screen appears.

<Image align="center" border={true} src="https://files.readme.io/643a951-small-b7.png" className="border" />

5. Select **Job function roles** for Assessment Only.

<Image align="center" border={true} src="https://files.readme.io/e18ed01-small-b8.png" className="border" />

6. Select the **Reader** role for Assessment Only.

<Image align="center" border={true} src="https://files.readme.io/75dcde9-small-b9.png" className="border" />

7. Select the **privileged administrator roles** for Assessment + Governance.

<Image align="center" border={true} src="https://files.readme.io/80c6667-small-b10.png" className="border" />

8. Select **Contributor** for Assessment + Governance.

<Image align="center" border={true} src="https://files.readme.io/4a08fe6-small-b11.png" className="border" />

9. Select **job function roles** for Assessment + Governance.

<Image align="center" border={true} src="https://files.readme.io/03b2fff-small-b12.png" className="border" />

10. Select the **Resource Policy Contributor** for Assessment + Governance.

<Image align="center" border={true} src="https://files.readme.io/042dcd2-small-b13.png" className="border" />

11. Ensure that the **User, group, or service principal** option is selected in the **Assign** **access to** field.
12. Click **+ Select members** and in the **Select** field, search and select the app that was created earlier. In this example, select **Test Customer 1.App**.

<Image align="center" border={true} src="https://files.readme.io/fcc3aa1-small-b14.png" className="border" />

13. Click the **Save** button to assign the role.

After the role is assigned, it will be listed in the **Role Assignments** tab.

> 📘 Note:
>
> The "Resource Policy Contributor" role assignment is required only if you intend to use Test Customer 1 to create policies for your Azure subscription.

<Callout icon="📘" theme="info">
  **Note: Storage Access**

  In addition to the subscription-level roles assigned in this step, the app also requires read access to the Blob Storage container where cost exports are stored. Refer to **[Step 1b: Assign Storage Access to the App](https://docs.corestack.io/v5.4/docs/pre-onboarding-for-azure-enterprise-agreements-ea#step-1b-assign-storage-access-to-the-app)** for instructions on assigning the **Storage Blob Data Reader** role at either the container level or storage account level.
</Callout>

## Step 5: Reservation Reader Role

> 📘 Note:
>
> You can skip this step if you don’t have any reserved instances in your subscription.

> 📘 Note:
>
> Be sure to update the Reservation Reader role that will be required for assigning roles to tenants.  Perform the following steps to update the Reservation Reader role: 
>
> 1. Navigate to **Microsoft Enterprise ID > Properties** in Azure. 
> 2. In the **Access Management for Azure resources** field, toggle the button to enable it. 
> 3. After enabling it, log out from the Azure portal and log back in to ensure that the changes are reflected. 
>
>    <Image align="center" border={true} src="https://files.readme.io/63e7e7b-a2.png" className="border" />

The platform requires the **Reservation Reader** role for the Test Customer 1.App to fetch the reserved instances in the subscription.

1. Navigate to **Virtual machines > Reservations > View**.

<Image align="center" border={true} src="https://files.readme.io/c16e8bc-small-b15.png" className="border" />

You can now see all the reserved instances in your subscription.

2. Click **Role Assignment**.

<Image align="center" border={true} src="https://files.readme.io/e74ff4b-small-b16.png" className="border" />

3. Click **+Add** and then click **Add role assignment**.

<Image align="center" border={true} src="https://files.readme.io/849722f-small-b17.png" className="border" />

4. In the **Assignment** **type** field, select **Job function roles**.

<Image align="center" border={true} src="https://files.readme.io/52028c6-small-b18.png" className="border" />

5. In the **Search** box, type **Reservations Reader** and select it from the search result and then click **Next**.

<Image align="center" border={true} src="https://files.readme.io/99d1c20-small-b19.png" className="border" />

6. Ensure that the **User, group, or service principal** option is selected in the **Assign access to** field.

7. Search and select the app that was created earlier. In this example, select **Test Customer 1.App** in the **Select** field.

8. Click **Save** button to assign the role.

# EA Scope for API Key Method

There are multiple scopes in the Azure EA level:

* **Billing Account level:** If you create an **API key** with EA administrator privileges, the platform can fetch all the **departments**, **accounts**, and **subscriptions** under the Azure Enrollment (EA) Parent Account.

<Image align="center" border={true} src="https://files.readme.io/39d6d1c-small-a2.png" className="border" />

* **Department level:** If you create an **API key** with department level administrator privileges, the platform can fetch only the **subscriptions** under that **specific department** in the Azure Enrollment (EA) Parent Account.

<Image align="center" border={true} src="https://files.readme.io/07c9a3f-small-a3.png" className="border" />

* **Account level:** If you create an **API key** with account administrator privileges, then the platform can fetch only the **subscriptions** under that **specific account** in the Azure Enrollment (EA) Parent Account.

<Image align="center" border={true} src="https://files.readme.io/23f36da-small-a4.png" className="border" />

# API Key Method

For onboarding an Azure EA account into the platform, the following steps need to be performed:

## Step 1: Fetch Enrollment ID

To retrieve the **Enrollment ID** of the subscription, perform the following steps:

1. Login to the Azure EA portal: [https://ea.azure.com/](https://ea.azure.com/)
2. On the left-side menu, click **Manage**.
3. Select the **Enrollment** tab at the top of the page. The **Enrollment** screen appears.
4. Copy the **Enrollment Number** from the **Enrollment** screen.

## Step 2: Fetch API Key

To generate and retrieve the **API Key** from the subscription, perform the following steps:

> 📘 Note:
>
> Azure EA is **read-only** and all operations are moved to the Azure portal.

1. Login to the Azure portal: [https://portal.azure.com/](https://portal.azure.com/)
2. Navigate to **Cost Management + Billing >** select **Billing Scope > Billing >** select the **Usage + charges >** select **Manage API Access Keys** on the top > perform the appropriate action:
   * To copy the existing primary or secondary key, click **Copy** in the **Primary Key** or **Secondary Key** section.
   * To regenerate a new key, click **Regenerate** in the **Primary Key** or **Secondary Key** section.

<Image align="center" border={true} src="https://files.readme.io/670e262-small-a1.png" className="border" />

## Why are these Permissions Required?

The platform requires  _Contributor_ access to the following Service Providers. However, the account owner can restrict access to specific services that will only be managed through the platform.

Following table explains the need for access to the service with the rationale:

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Azure Provider
      </th>

      <th>
        Product/Category
      </th>

      <th>
        Reader Access (For Discovery)
      </th>

      <th>
        Contributor Access (For Actions)
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Microsoft.Compute
      </td>

      <td>
        Virtual Machines

        Virtual Machines Scale Sets

        Virtual Machines Sizes

        Availability Sets

        Image Publishers

        Images

        Disks
      </td>

      <td>
        Mandatory
      </td>

      <td>
        Mandatory
      </td>
    </tr>

    <tr>
      <td>
        Microsoft.ContainerInstance
      </td>

      <td>
        Container Groups
      </td>

      <td>
        Preferred
      </td>

      <td>
        Optional
      </td>
    </tr>

    <tr>
      <td>
        Microsoft.ContainerRegistry
      </td>

      <td>
        Container Registry
      </td>

      <td>
        Preferred
      </td>

      <td>
        Optional
      </td>
    </tr>

    <tr>
      <td>
        Microsoft.ContainerService
      </td>

      <td>
        Container Service

        Kubernetes
      </td>

      <td>
        Preferred
      </td>

      <td>
        Optional
      </td>
    </tr>

    <tr>
      <td>
        Microsoft.Storage
      </td>

      <td>
        Storage accounts

        Storage Snapshots
      </td>

      <td>
        Mandatory
      </td>

      <td>
        Mandatory
      </td>
    </tr>

    <tr>
      <td>
        Microsoft.RecoveryServices
      </td>

      <td>
        Recovery Vault
      </td>

      <td>
        Preferred
      </td>

      <td>
        Optional
      </td>
    </tr>

    <tr>
      <td>
        Microsoft.Network
      </td>

      <td>
        Route Tables

        Network Security Group

        Virtual Networks

        Public IP Address

        Traffic Manager Profiles

        Load Balancer

        Express Routes

        Application Gateway

        Application Gateway

        Available SSL Policy
      </td>

      <td>
        Mandatory
      </td>

      <td>
        Mandatory
      </td>
    </tr>

    <tr>
      <td>
        Microsoft.Sql
      </td>

      <td>
        SQL
      </td>

      <td>
        Preferred
      </td>

      <td>
        Optional
      </td>
    </tr>

    <tr>
      <td>
        Microsoft.DBforPostgreSQL
      </td>

      <td>
        PGSQL
      </td>

      <td>
        Preferred
      </td>

      <td>
        Optional
      </td>
    </tr>

    <tr>
      <td>
        Microsoft.DBforMySQL
      </td>

      <td>
        Mysql
      </td>

      <td>
        Preferred
      </td>

      <td>
        Optional
      </td>
    </tr>
  </tbody>
</Table>

* **Preferable:** Access is not mandatory. However, some of the automation features will be not functional without the required access. You can exclude them for “_Assessment-Only_”.
* **Optional:** Not mandatory, similar to that of Preferable. Core features will continue to work. Some low-level actions will have an Impact. You can exclude them for “_Assessment-Only_”.
* **Mandatory:** Non-negotiable. Even to onboard account with read-only permissions (“_Assessment-Only_”), these access details would be needed.

## Impact on the Azure Subscription

If you intend to use the platform for remediation and automation, it creates resources and applies some configurations in Azure while configuring these capabilities in the platform.

### Alert Rules and Alert Actions:

Alert rules will be created when monitoring thresholds are configured as part of the _Operations – Alerts_ module.

A new alert action will be added to the created rules to invoke the platform notification webhook when threshold alert is triggered.

### Azure Policy

The platform will create the Policy Definitions and Assignments based on the GuardRails you prefer to set-up for your Azure Subscription.

### Security Center

The platform will enable the Free-tier or Standard Tier for the resources based on the security configurations.

**Note:** (Enabling Standard Tier has cost implications, please exercise caution during configuration).

## Billing Impact Due to Onboarding

There is no billing impact as such in configuring your account with the platform until certain services are consumed through it.

The following table shows a few areas where there might be cost implications:

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Feature
      </th>

      <th>
        Free Units Included
      </th>

      <th>
        Price
      </th>

      <th>
        CS Remarks
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Alert Notifications
      </td>

      <td>
        100,000 web hooks per month
      </td>

      <td>
        $0.60/1,000,000 web hooks
      </td>

      <td>
        None
      </td>
    </tr>

    <tr>
      <td>
        Dynamic Thresholds
      </td>

      <td>
        None
      </td>

      <td>
        $0.10 per dynamic threshold per month
      </td>

      <td>
        The platform does not create Dynamic Thresholds as part of account onboarding. However, you can configure through an Operations template, if required.
      </td>
    </tr>

    <tr>
      <td>
        Azure Security Center
      </td>

      <td>
        Free Tier
      </td>

      <td>
        Pricing varies per resource type.
      </td>

      <td>
        Standard Tier, if opted into, will have higher cost impact.  
        _Refer to[Azure pricing page](https://azure.microsoft.com/en-in/pricing/details/azure-defender/) for more details._
      </td>
    </tr>

    <tr>
      <td>
        Monitoring Metrics
      </td>

      <td>
        10 monitored metric time-series per month
      </td>

      <td>
        $0.10 per metric time-series monitored per month
      </td>

      <td>
        None
      </td>
    </tr>
  </tbody>
</Table>

<br />

# Enrollment Reader Permission for MACC

For an Azure EA account, to get the Microsoft Azure Consumption Commitment (MACC) data in the **Azure MACC** widget, the _**Enrollment Reader**_ permission is required. You need to provide the permissions through the following APIs:

1. **Assign Role Assignment**
   ```
   PUT /providers/Microsoft.Billing/billingAccounts/(Enrollment ID)/billingRoleAssignments/2c5e615e-86da-46f2-86e9-da4075bed88b?api-version=2019-10-01-preview  
   Request Body: {  
     "properties": {  
       "principalId": "Your servicePrincipalId",  
       "principalTenantId": "your tenantId where you have your ServicePrincipal",  
       "roleDefinitionId": "/providers/Microsoft.Billing/billingAccounts/(EnrollmentID)/billingRoleDefinitions/24f8edb6-1668-4659-b5e2-40bb5f3a7d7e"  
     }  
   }
   ```
   <br />
2. **Verify Role Assignment**
   ```
   GET /providers/Microsoft.Billing/billingAccounts/(EnrollmentID)/billingRoleAssignments?api-version=2019-10-01-preview
   ```
