---
title: Azure Prerequisites for Assessments
excerpt: >-
  Learn about the onboarding prerequesites for onboarding Azure cloud accounts
  for Assessments.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: Assessments
---
# Introduction

There are certain prerequisites that need to be set up in your Azure Subscription before it can be onboarded into the platform and used for Assessments.

While the specific steps vary depending on which type of cloud account you want to onboard form Azure (e.g. PAYG, CSP, etc.), in general for Azure Subscriptions you will have to create an **App Registration** for the platform and then provide the appropriate role assignment for that app for the *Assessment + Automation* onboarding option.

In this user guide, we'll cover the different steps you need to follow to properly configure the prerequisites in your Azure cloud account(s) based on which type of account(s) you're onboarding.

# Prerequisites for Azure Subscriptions (Pay as You Go)

The platform uses Daemon Application scenario with Client Credentials flow for OAut2.0 flow and grant type as depicted [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/authentication-flows-app-scenarios). Client Credential flow requires a valid Application registration to be created for a specific Azure subscription to successfully allow access to the required Azure resources. 

To onboard your Azure subscription into the platform, the following values must be generated/copied from your Azure console and configured in the platform. 

1. **Tenant ID**
2. **Application ID**
3. **Application Secret**
4. **Subscription Information**

As you retrieve each of these values, keep them ready in a notepad to be able to copy paste into the platform while onboarding. 

## Step 1: Fetch Tenant ID

1. Login to the Azure Portal ([https://portal.azure.com](https://portal.azure.com)). 
2. Navigate to **Azure Active Directory**. 
3. Click **Properties**. The *Properties* screen appears. 
4. The **Tenant ID** value will be displayed on the *Properties* screen. 
5. Click on the **Copy** icon to copy the *Tenant ID*. 

## Step 2: Fetch Application ID

1. Navigate to **Azure Active Directory > App registrations > New registration** in the Azure Portal. The *Register an application* screen appears. 
2. Provide a name for the application, such as *"Test Customer 1.App"*. 

The other fields can be left with the default options. 

3. The value of the *Supported account types* field can be **Single Tenant**. 
4. The value of the *Redirect URI* field can be *blank*. 
5. Click **Register** button. 

The application will be registered, and the **Application ID** (*Client ID*) will be displayed in the *Overview* screen. Copy the *Application ID*. 

## Step 3: Fetch Application Secret

Application Secret is the password or key that you need to provide for the specific app that was just created. 

1. Navigate to **Certificates & secrets** from the *Overview* screen. 
2. Click **New client secret**. 
3. Provide a description and expiry duration for the secret. You can leave the duration with the default value of 1 year. You can revoke this anytime later, if required. 
4. Click **Add** button. The **Client secret** will be created and displayed. Ensure that you copy this value since you cannot retrieve this later. 

## Step 4: Fetch Subscription Information

1. Navigate to **Subscriptions** in the Azure Portal. A list of subscriptions will be listed under the selected AD Tenant. 
2. Select the *Subscription* that will be used for onboarding into Test Customer 1. The *Overview* screen appears. 
3. The subscription details will be displayed in the *Overview* screen. 
4. Copy the **Subscription ID** and **Subscription Name** values. 

## Step 5: IAM Access for App

The app that is created in Step 2 must have the required access within the subscription. To provide the access, please follow the below steps: 

1. Navigate to **Subscriptions** in the Azure Portal. 
2. Select **Access Control (IAM)**. 
3. Click **+ Add** and select **Add role assignment**. *Add role assignment* screen appears. 
4. Select **Reader** in the *Role* drop-down (*Contributor* can also be selected later, but *Reader* is required at a minimum).
5. Ensure that the **Azure AD user, group, or service principal** option is selected in the *Assign access to* field. 
6. Search and select the app that was created earlier – in this example *"Test Customer 1.App"* – in the *Select* field. 
7. Click the **Save** button to assign the role. 

Once the role is assigned, it will be listed in the *Role Assignments* tab. 

8. Repeat the ***steps 3 to 7*** as specified above, but with **Resource Policy Contributor** selected in the *Role* drop-down and everything else remaining the same. This is required for Test Customer 1 to create policies for your Azure subscription. 

> 📘 Note:
>
> In order to properly enable Test Customer 1 Assessments for you Azure cloud accounts, at a minimum you must add the **Reader** and **Resource Policy Contributor**roles for subscriptions that will be onboarded with **Assessment + Governance** option. Other roles can be selected afterwards, but users must select these two at least.

Once the role is assigned, it will be listed in the *Role Assignments* tab. 

Copy all these details and provide them while onboarding your Azure Subscription into Test Customer 1. 

# Prerequisites for Azure CSP Direct accounts

Onboarding an **Azure CSP Direct account** allows you to discover and onboard the Azure CSP Subscriptions and Azure CSP Customer accounts available within the specific Azure CSP Direct account. Also, new Azure CSP Customer accounts can be created under an onboarded Azure CSP Direct account from Test Customer 1 itself. 

**Once the CSP Direct Account is onboarded, you will need to onboard each CSP Subscription afterwards.**

Based on the authentication type you choose while onboarding the Azure CSP Direct account, the following information must be retrieved from the Azure console. 

## 1. App-only based

The following values must be generated/copied from your Microsoft Partner Dashboard (`partner.microsoft.com`) and configured in Test Customer 1. 

1. Login to the Microsoft Partner Dashboard using a **global admin** account: [https://partner.microsoft.com](https://partner.microsoft.com).
2. Select **Account Settings** in the **Settings** menu in the top right (Gear Symbol). 
3. Select **App management** in the *Account Settings* screen. 
4. If you do not already have an existing app, add a new **web app**. 
5. If you have an existing web app, click **Add key** button. 
6. Copy the app registration information such as *Application ID* and *Application Secret*. 

You can retrieve the **Tenant ID** (*Microsoft ID*) from the *Azure AD Profile* screen in the Microsoft Partner Dashboard. 

Copy all these details (*Tenant ID, Application ID,* and *Application Secret*) and provide them while onboarding your Azure CSP Direct account into Test Customer 1 using *App-only* based authentication. 

## 2. Authorization code based

### User account permissions (only for Authorization Code based):

The following permissions must be configured in your Azure CSP Direct Account before onboarding. 

<UL>
<li>You must login as a <i>Global Admin</i> into the Partner Center and create a user for Partner Center with the following privileges:</li>
<UL style="list-style-type:circle;">
<li><b>Billing Admin:</b> To view rates, usage, and invoice details.</li>
<li><b>Sales Agent:</b> To create and manage customers and their subscriptions.</li>
</UL>
<li>A secure application registered with necessary API permissions should be provided.</li>
</UL>

To enable API access for your Azure CSP Direct account: 

1. Navigate to **API permissions** from the *Overview* screen. 
2. Click **Add a permission**. The *Request API permissions* screen appears. 
3. Search for **Microsoft Partner Center API** in the *Request API permissions* screen. 
4. Select **Microsoft Partner Center API** and enable **user\_impersonation** checkbox. 
5. Set the *Delegated Permissions* to **Partner Center**. 
6. Click **Add permissions**. The *Configured permissions* screen appears. 
7. Click **Grant admin consent**. 

The following values must be generated/copied additionally along with the other information while onboarding an Azure CSP Direct account using *Authorization Code* option. 

#### Redirect URI:

The following redirect URI that is configured while registering an application to generate the application ID must be used: `http://localhost/`

#### Authorization Code:

1. Construct an URL in the following format:\
   `https://login.microsoftonline.com/<Tenant ID>/oauth2/authorize?client_id=<Client ID>&redirect_uri=<Redirect URI>&response_type=code&prompt=admin_consent`
2. Open an *InPrivate\_or\_Incognito mode* of browser window and access the above URL.   
3. Login using your *Admin (GA + Admin Agent)* credentials and accept when prompted. 
4. The page will be redirected to the *Redirect URI*, but the address bar will have the **Authorization Code** specified after `code=`. 

> 📘 Note:
>
> The values retrieved in the earlier steps can be used instead of `<Tenant ID>`, `<Client ID>`, and `<Redirect URI>` specified in the URL format.

Copy and provide these details additionally in Test Customer 1 while onboarding your Azure CSP Direct account using *Authorization Code* based authentication.

# Prerequisites for Azure CSP Subscriptions

Once an Azure CSP Direct account is onboarded into Test Customer 1, the associated Azure CSP Subscriptions will be discovered and listed in Test Customer 1. An Azure CSP Subscription from the list of discovered subscriptions can then be onboarded into Test Customer 1. But, there are certain pre-requisites that need to be set up in your Azure CSP Subscription before it can be onboarded into Test Customer 1. 

Test Customer 1 uses Daemon Application scenario with Client Credentials flow for OAut2.0 flow and grant type as depicted [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/authentication-flows-app-scenarios). Client Credential flow requires a valid Application registration to be created for a specific Azure subscription to successfully allow access to the required Azure resources. 

To onboard your Azure subscription into Test Customer 1, the following values must be generated/copied from your Azure console and configured in Test Customer 1. 

1. **Tenant ID**
2. **Application ID**
3. **Application Secret**
4. **Subscription Information**

As you retrieve each of these values, keep them ready in a notepad to be able to copy paste into Test Customer 1 while onboarding. 

## Step 1: Fetch Tenant ID

1. Login to the Azure Portal ([https://portal.azure.com](https://portal.azure.com)). 
2. Navigate to **Azure Active Directory**. 
3. Click **Properties**. The *Properties* screen appears. 
4. The **Tenant ID** value will be displayed on the *Properties* screen. 
5. Click on the **Copy** icon to copy the Tenant ID. 

## Step 2: Fetch Application ID

1. Navigate to **Azure Active Directory > App registrations > New registration** in the Azure Portal. The *Register an application* screen appears. 
2. Provide a name for the application, such as *"Test Customer 1.App"*. 

The other fields can be left with the default options. 

3. The value of the *Supported account types* field can be **Single Tenant**. 
4. The value of the *Redirect URI* field can be *blank*. 
5. Click **Register** button. 

The application will be registered, and the **Application ID** (*Client ID*) will be displayed in the *Overview* screen. Copy the *Application ID*. 

## Step 3: Fetch Application Secret

The Application Secret is the password or key that you need to provide for the specific app that was just created. 

1. Navigate to **Certificates & secrets** from the *Overview* screen. 
2. Click **New client secret**. 
3. Provide a description and expiry duration for the secret. You can leave the duration with the default value of 1 year. You can revoke this anytime later, if required. 
4. Click **Add** button. The **Client secret** will be created and displayed. Ensure that you copy this **Secret Value** since you cannot retrieve this later. We will use this later, NOT the **Secret ID**.

## Step 4: Fetch Subscription Information

1. Navigate to **Subscriptions** in the Azure Portal. A list of subscriptions will be listed under the selected AD Tenant. 
2. Select the *Subscription* that will be used for onboarding into Test Customer 1. The *Overview* screen appears. 
3. The subscription details will be displayed in the *Overview* screen. 
4. Copy the **Subscription ID** and **Subscription Name** values. 

## Step 5: IAM Access for App

The app that is created in Step 2 must have the required access within the subscription. To provide the access, please follow the below steps: 

1. Navigate to **Subscriptions** in the Azure Portal. 
2. Select **Access Control (IAM)**. 
3. Click **+ Add** and select **Add role assignment**. *Add role assignment* screen appears. 
4. Select **Reader** in the *Role* drop-down (*Contributor* can also be selected later, but *Reader* is required at a minimum).
5. Ensure that the **Azure AD user, group, or service principal** option is selected in the *Assign access to* field. 
6. Search and select the app that was created earlier – in this example *"Test Customer 1.App"* – in the *Select* field. 
7. Click **Save** button to assign the role. 

Once the role is assigned, it will be listed in the *Role Assignments* tab. 

8. Repeat the ***steps 3 to 7*** as specified above, but with **Resource Policy Contributor** selected in the *Role* drop-down and everything else remaining the same. This is required for Test Customer 1 to create policies for your Azure subscription. 

> 📘 Note:
>
> In order to properly enable Test Customer 1 Assessments for you Azure cloud accounts, at a minimum you must add the **Reader** and **Resource Policy Contributor**roles for subscriptions that will be onboarded with **Assessment + Governance** option. Other roles can be selected afterwards, but users must select these two at least.

Once the role is assigned, it will be listed in the *Role Assignments* tab. 

Copy all these details and provide them while onboarding your Azure Subscription into Test Customer 1. 

# Prerequisites for Azure EA Parent Accounts

There are certain pre-requisites that need to be set up in your Azure Subscription before it can be onboarded into Test Customer 1. 

Test Customer 1 uses the Daemon Application scenario with Client Credentials flow for OAuth2.0 flow and grant type as depicted [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/authentication-flows-app-scenarios). Client Credential flow requires a valid Application registration to be created for a specific Azure subscription to successfully allow access to the required Azure resources.

There are two authentication options available to onboard an Azure EA account to Test Customer 1, with two options to choose from:

1. **Application Method**
2. **API Key Method**

> 📘 Note:
>
> * If the Azure subscription's value is $0, this will not be displayed under the Azure EA Parent Account in Test Customer 1 for onboarding. However, this will start listing after the cost data is available in the subscription.
> * This kind of account is used for Billing Purposes only. No resources will be associated.

## Prerequisites for Application Method of Onboarding

* The resource provider **Microsoft.CostManagementExports** should be registered in the subscription level **(it is part of the script in step 1)**.
* The storage account is needed to store the exported cost data under the same tenant subscription.
* Run the script in the billing scope level to export the last three months cost and daily month-to-date cost **(script available in step 1)**.

## Application Method

To onboard your Azure Enrollment subscriptions into Test Customer 1, the following values must be generated/copied from your Azure console and configured in Test Customer 1:

1. **Tenant ID**
2. **Application ID**
3. **Application Secret**

As you retrieve each of these values, keep them ready in a notepad to be able to copy and paste into Test Customer 1 during the onboarding steps.

### Step 1: Fetch Storage Account and Report Path

A data export must be created to export cost data of the subscription. To configure the data export and retrieve its storage account and report path information, perform the following steps:

1. Login to the Azure portal: [https://portal.azure.com/](https://portal.azure.com/)

2. Open the **CloudShell** on the top.

<Image align="center" className="border" border={true} src="https://files.readme.io/006dacd-z1.png" />

3. Run the below script to create required cost exports automatically. Some of the fields are explained below:

   > 📘 Note:
   >
   > * The script will create a new export along with the new storage blob container and directory. It will also create an export for the last three months and store it in a storage blob container for each and every month and month-to-date costs.
   > * The below script will take 15 - 20 minutes to complete the cost export. Meanwhile, proceed with "Step 2: Fetch Storage Account and Report Path".

   * ***\{billingAccountId}*** = Azure EA Enrollment ID
   * ***\{subscription\_id}*** = Subscription ID of where the storage account was created.
   * ***\{storageAccount\_name}*** = Name of the storage account that is created for cost export.
   * ***\{resourcegroup\_name}*** = Mention the resource group name where the storage account is created.
   * ***\{TimePeriodFrom}*** = Mention the start date of the previous three month to export (for example, February '2023-02-01T00:00:00Z').
   * ***\{TimePeriodTo}*** = Mention the end date of previous three month to export (for example, February '2023-02-28T00:00:00Z').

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
  DestinationRootFolderPath = 'csdirectory'
  Format = 'Csv'
}
New-AzCostManagementExport @Params
Invoke-AzCostManagementExecuteExport -ExportName cscostexport -Scope 'providers/Microsoft.Billing/billingAccounts/{billingAccountId}'
Start-Sleep -Seconds 10
Exit
```

4. In the search bar at the top of the screen, search for **Cost Management + Billing**.

<Image align="center" className="border" border={true} src="https://files.readme.io/7804e39-z2.png" />

5. In the **Billing scopes** field, ensure that the required enrollment account is selected.

<Image align="center" className="border" border={true} src="https://files.readme.io/dc64a39-z3.png" />

6. Select **Settings > Exports** and select the export that is created using the above script. For example, **cscostexport**.

<Image align="center" className="border" border={true} src="https://files.readme.io/65da2de-z4.png" />

7. Verify the exports execution run history; count should be **4**.

<Image align="center" className="border" border={true} src="https://files.readme.io/ee52d43-z5.png" />

8. Select the storage account used for ***cscostexport***.
9. Copy the values from the **Export name, Storage account, Container**, and **Directory** fields that were used while creating the data export.

* The Storage account name will be used in the **Storage Account** field in Test Customer 1.
* The Export name, Container, and Directory values will be used for the **Report Path** field in Test Customer 1. The **Report Path** must be entered in this format: `<container name>/<directory path>/<export name>`

Copy all the details from the above step in a safe location and provide them while onboarding your Azure Subscription account in Test Customer 1.

<Image align="center" className="border" border={true} src="https://files.readme.io/be0d756-z6.png" />

> 📘 Note:
>
> The last three months export and daily export data will be available for reference.
>
> For example: in the location *costexport/costdataexport/cscostexport*.

### Step 2: Fetch Application ID and Tenant ID

1. In the Azure Portal, navigate to **Azure Active Directory > App registrations > New registration**. The **Register an application** screen appears.

<Image align="center" className="border" border={true} src="https://files.readme.io/4c58ff3-c1.png" />

2. On the left pane, click **App registration** and click **+ New registration**.

<Image align="center" className="border" border={true} src="https://files.readme.io/5a330e4-small-b2.png" />

3. In the **Name** box, type a name for the application, for example, *Test Customer 1.App*.

<Image align="center" className="border" border={true} src="https://files.readme.io/af61200-small-b3.png" />

The other fields can be left with the default options.

* The value of the **Supported account types** field can be **Single Tenant**.
* The value of the **Redirect URI** field can be **blank**.

4. Click **Register**.

The application will be registered, and the **Application (client) ID** and **Directory (tenant) ID** will be displayed on the **Overview** screen. Copy the **Application ID** and the **Tenant ID** and paste the details in a notepad.

<Image align="center" className="border" border={true} src="https://files.readme.io/5da5758-small-b4.png" />

### Step 3: Fetch Application Secret

The **Application Secret** is the password or key that you need to provide for the specific app that was just created.

1. On the **Overview** screen, click **Certificates & secrets**.
2. Click **+ New client secret**.
3. Provide a description and expiry duration for the secret. You can leave the duration with the default value of 1 year. You can revoke this anytime later, if required.
4. Click **Add**. The **Client secret** will be created and displayed.

<Image align="center" className="border" border={true} src="https://files.readme.io/c6eaffe-small-b5.png" />

> 📘 Note:
>
> Ensure that you copy this secret value and paste it in a notepad, since you cannot retrieve this later.

<Image align="center" className="border" border={true} src="https://files.readme.io/a1c341a-small-b6.png" />

### Step 4: IAM Access for App

The app that is created in **Step 1** must have the required access within the subscription. To provide that access, follow the below steps:

1. In the Azure Portal, navigate to **Subscriptions** .

2. Select the **Subscription** that will be used for onboarding into Test Customer 1. The **Overview** screen appears.

3. Click **Access Control (IAM)**.

4. Click **+ Add** and then click to select **Add role assignment**. The **Add role** **assignment** screen appears.

<Image align="center" className="border" border={true} src="https://files.readme.io/643a951-small-b7.png" />

5. Select the **privileged administrator roles**.

![](https://files.readme.io/80c6667-small-b10.png)

6. Select **Contributor**. 

<Image align="center" className="border" border={true} src="https://files.readme.io/4a08fe6-small-b11.png" />

7. Select **job function roles**.

<Image align="center" className="border" border={true} src="https://files.readme.io/03b2fff-small-b12.png" />

8. Select the **Resource Policy Contributor**.

<Image align="center" className="border" border={true} src="https://files.readme.io/042dcd2-small-b13.png" />

9. Ensure that the **User, group, or service principal** option is selected in the **Assign** **access to** field.
10. Click **+ Select members** and in the **Select** field, search and select the app that was created earlier. In this example, select **Test Customer 1.App**.

<Image align="center" className="border" border={true} src="https://files.readme.io/fcc3aa1-small-b14.png" />

11. Click the **Save** button to assign the role.

After the role is assigned, it will be listed in the **Role Assignments** tab.

> 📘 Note:
>
> The "Resource Policy Contributor" role assignment is required for Test Customer 1 to create policies for your Azure subscription.

### Step 5: Reservation Reader Role

> 🚧 Note:
>
> You can skip this step if you don’t have any reserved instances in your subscription.

Test Customer 1 requires the **Reservation Reader** role for the Test Customer 1.App to fetch the reserved instances in the subscription.

1. Navigate to **Virtual machines > Reservations > View**.

<Image align="center" className="border" border={true} src="https://files.readme.io/c16e8bc-small-b15.png" />

You can now see all the reserved instances in your subscription.

2. Click **Role Assignment**.

<Image align="center" className="border" border={true} src="https://files.readme.io/e74ff4b-small-b16.png" />

3. Click **+Add** and then click **Add role assignment**.

<Image align="center" className="border" border={true} src="https://files.readme.io/849722f-small-b17.png" />

4. In the **Assignment type** field, select **Job function roles**.

<Image align="center" className="border" border={true} src="https://files.readme.io/52028c6-small-b18.png" />

5. In the **Search** box, type **Reservations Reader** and select it from the search result and then click **Next**.

<Image align="center" className="border" border={true} src="https://files.readme.io/99d1c20-small-b19.png" />

6. Ensure that the **User, group, or service principal** option is selected in the **Assign access to** field.

7. Search and select the app that was created earlier. In this example, select **Test Customer 1.App** in the **Select** field.

8. Click **Save** button to assign the role.

## API Key Method

For onboarding an Azure EA account into Test Customer 1 using the API Key method, the following steps need to be performed:

### Step 1: Fetch Enrollment ID

To retrieve the **Enrollment ID** of the subscription, perform the following steps:

1. Login to the Azure EA portal: [https://ea.azure.com/](https://ea.azure.com/)
2. On the left-side menu, click **Manage**.
3. Select the **Enrollment** tab at the top of the page. The **Enrollment** screen appears.
4. Copy the **Enrollment Number** from the **Enrollment** screen.

### Step 2: Fetch API Key

To generate and retrieve the **API Key** from the subscription, perform the following steps:

> 📘 Note:
>
> Azure EA is **read-only** and all operations are moved to the Azure portal.

1. Login to the Azure portal: [https://portal.azure.com/](https://portal.azure.com/)
2. Navigate to **Cost Management + Billing >** select **Billing Scope > Billing >** select the **Usage + charges >** select **Manage API Access Keys** on the top > perform the appropriate action:
   * To copy the existing primary or secondary key, click **Copy** in the **Primary Key** or **Secondary Key** section.
   * To regenerate a new key, click **Regenerate** in the **Primary Key** or **Secondary Key** section.

<Image align="center" className="border" border={true} src="https://files.readme.io/670e262-small-a1.png" />

# Prerequisites for Azure EA Subscriptions

There are certain prerequisites that need to be set up in your **Azure Enrollment Subscription** tenant before it can be onboarded into Test Customer 1.

Test Customer 1 uses Daemon Application scenario with Client Credentials flow for OAut2.0 flow and grant type as depicted [here](https://learn.microsoft.com/en-us/azure/active-directory/develop/authentication-flows-app-scenarios). Client Credential flow requires a valid Application registration to be created for a specific Azure Enrollment subscription. This will successfully allow access to the required Azure resources.

To onboard your Azure Enrollment subscriptions into Test Customer 1, the following values must be generated/copied from your Azure console and configured in Test Customer 1:

1. **Tenant ID**
2. **Application ID**
3. **Application Secret**

As you retrieve each of these values, keep them ready in a notepad to be able to copy and paste into Test Customer 1 while onboarding.

> ❗️ Note:
>
> Before onboarding the Azure Enrollment (EA) subscription, it is mandatory to onboard the Azure Enrollment (EA) parent account in Test Customer 1. This is covered in the previous section of this user guide.

## Step 1: Fetch Application ID and Tenant ID

1. On the Azure Portal, navigate to **Azure Active Directory > App registrations > New registration**. The **Register an application** screen appears.

<Image align="center" className="border" border={true} src="https://files.readme.io/08d0a50-small-a1.png" />

2. On the left pane, click **App registration** and click **+ New registration**.

<Image align="center" className="border" border={true} src="https://files.readme.io/2e47267-small-a2.png" />

3. In the **Name** box, type a name for the application, for example, *Test Customer 1.App*.

<Image align="center" className="border" border={true} src="https://files.readme.io/b288829-small-a3.png" />

The other fields can be left with the default options.

* The value of the **Supported account types** field can be **Single Tenant**.
* The value of the **Redirect URI** field can be **blank**.

4. Click **Register**.

The application will be registered, and the **Application (client) ID** and **Directory (tenant) ID** will be displayed on the **Overview** screen. Copy the **Application ID** and the **Tenant ID** and paste the details in a notepad.

<Image align="center" className="border" border={true} src="https://files.readme.io/79dcbd9-small-a4.png" />

## Step 2: Fetch Application Secret

Application Secret is the password or key that you need to provide for the specific app that was just created.

1. On the **Overview** screen, click **Certificates & secrets**.
2. Click **+ New client secret**.
3. Provide a description and expiry duration for the secret. You can leave the duration with the default value of 1 year. You can revoke this anytime later, if required.
4. Click **Add**. The **Client secret** will be created and displayed.

<Image align="center" className="border" border={true} src="https://files.readme.io/38cd68c-small-a5.png" />

> 📘 Note:
>
> Ensure that you copy this secret value and paste it in a notepad, since you cannot retrieve this later.

<Image align="center" className="border" border={true} src="https://files.readme.io/d8d1a19-small-a6.png" />

## Step 3: IAM Access for App

The app that is created in Step 1 must have the required access within the subscription. To provide the access, follow the below steps:

1. In the Azure Portal, navigate to **Subscriptions** .

2. Click **Access Control (IAM)**.

3. Click **+ Add** and then click to select **Add role assignment**. The **Add role** **assignment** screen appears.

<Image align="center" className="border" border={true} src="https://files.readme.io/9a36909-small-a7.png" />

4. Select the **privileged administrator roles**.

<Image align="center" className="border" border={true} src="https://files.readme.io/f4a5490-small-a10.png" />

5. Select **Contributor**.

<Image align="center" className="border" border={true} src="https://files.readme.io/be67223-small-a11.png" />

6. Select **job function roles**.

<Image align="center" className="border" border={true} src="https://files.readme.io/bda2706-small-a12.png" />

7. Select the **Resource Policy Contributor**.

<Image align="center" className="border" border={true} src="https://files.readme.io/bc2588e-small-a13.png" />

8. In the **Assign** **access to** field, ensure that the **User, group, or service principal** option is selected.
9. Click **+ Select members** and in the **Select** field, search and select the app that was created earlier. In this example, select **Test Customer 1.App**.

<Image align="center" className="border" border={true} src="https://files.readme.io/175ee15-small-a14.png" />

10. Click the **Save** button to assign the role.

After the role is assigned, it will be listed in the **Role Assignments** tab.

> 📘 Note:
>
> The "Resource Policy Contributor" role assignment is required for Test Customer 1 to create policies for your Azure subscription.

### Step 4: Reservation Reader Role

Test Customer 1 requires Reservation Reader role for Test Customer 1.App to fetch the reserved instances in the subscription.

> 🚧 Note:
>
> You can skip this step if you don’t have any reserved instances in your subscription.

1. Navigate to **Virtual machines > Reservations > View**.

<Image align="center" className="border" border={true} src="https://files.readme.io/3e849f4-small-a15.png" />

You can now see all the reserved instances in your subscription.

2. Click **Role Assignment**.

<Image align="center" className="border" border={true} src="https://files.readme.io/b097316-small-a16.png" />

3. Click **+Add** and then click **Add role assignment**.

<Image align="center" className="border" border={true} src="https://files.readme.io/73306e6-small-a17.png" />

4. In the **Assignment** type field, select **Job function roles**.

<Image align="center" className="border" border={true} src="https://files.readme.io/fd4e67e-small-a18.png" />

5. In the **Search** box, type **Reservations Reader** and select it from the search result and then click **Next**.

<Image align="center" className="border" border={true} src="https://files.readme.io/fb1b5a3-small-a19.png" />

6. Ensure that the **User, group, or service principal** option is selected in the **Assign access to** field.

7. Search and select the app that was created earlier. In this example, select **Test Customer 1.App** in the **Select** field.

8. Click **Save** button to assign the role.

Copy all these details and provide them while onboarding your Azure Subscription into Test Customer 1.

# Next steps

Now that you understand how to create the necessary roles and permissions in your Azure environment to onboard your Azure cloud account(s) into Test Customer 1 so that you can fully utilize Test Customer 1 Assessments, you can proceed to the [Azure onboarding for Test Customer 1 Assessments user guide](https://docs.corestack.io/docs/azure-onboarding-for-corestack-assessments).
