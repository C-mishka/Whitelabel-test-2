---
title: Pre-Onboarding for Azure Subscriptions (PayG, CSP Indirect)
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
      slug: how-to-onboard-an-azure-subscription-pay-as-you-go
      title: How to Onboard an Azure Subscription (Pay as You Go)
category:
  uri: Settings
---
# Introduction

This user guide will explain how to perform the pre-onboarding steps required for onboarding an Azure Subscription (i.e. *Pay-As-You-Go* aka *PAYG, CSP indirect & Sponsorship*) into the platform.

# Pre-onboarding

There are certain prerequisites that need to be set up in your Azure Subscription before it can be onboarded into the platform. 

The platform uses Daemon Application scenario with Client Credentials flow for OAuth 2.0 flow and grant type as depicted [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/authentication-flows-app-scenarios). Client Credential flow requires a valid Application registration to be created for a specific Azure subscription to successfully allow access to the required Azure resources. 

To onboard your Azure subscription into the platform, the following values must be generated/copied from your Azure console and configured in the platform. 

1. **Tenant ID**
2. **Application ID**
3. **Application Secret**
4. **Subscription Information**

As you retrieve each of these values, keep them ready in a notepad to be able to copy/paste into the platform while onboarding. 

## Step 1: Fetch Tenant ID

1. Login to the Azure Portal ([https://portal.azure.com](https://portal.azure.com)). 
2. Navigate to **Azure Active Directory ( Microsoft Entra ID)**. 
3. Click **Properties**. The *Properties* screen appears. 
4. The **Tenant ID** value will be displayed on the *Properties* screen. 
5. Click on the *Copy* icon to copy the *Tenant ID*. 

## Step 2: Fetch Application ID

1. Navigate to **Azure Active Directory > App registrations > New registration** in the Azure Portal. The *Register an application* screen appears. 
2. Provide a name for the application, such as “*Test Customer 1.App*”. 

The other fields can be left with the default options. 

3. The value of the *Supported account types* field can be **Single Tenant**. 
4. The value of the *Redirect URI* field can be *blank*. 
5. Click **Register** button. 

The application will be registered, and the **Application ID** (*Client ID*) will be displayed in the *Overview* screen. Copy the *Application ID*. 

## Step 3: Fetch Application Secret

Application Secret is the password or key that you need to provide for the specific app that was just created. 

1. Navigate to **Certificates & secrets** from the *Overview* screen under Manage sub section. 
2. Click **New client secret**. 
3. Provide a description and expiry duration for the secret. You can leave the duration with the default value of 1 year. You can revoke this anytime later, if required. 
4. Click **Add** button. The **Client secret** will be created and displayed. Ensure that you copy this value since you cannot retrieve this later. 

## Step 4: Fetch Subscription Information

1. Navigate to **Subscriptions** in the Azure Portal. A list of subscriptions will be listed under the selected AD Tenant. 
2. Select the *Subscription* that will be used for onboarding into the platform. The *Overview* screen appears. 
3. The subscription details will be displayed in the *Overview* screen. 
4. Copy the **Subscription ID** and **Subscription Name** values. 

## Step 5: IAM Access for App

The app that is created in Step 2 must have the required access within the subscription. To provide the access, please follow the below steps: 

1. Navigate to **Subscriptions** in the Azure Portal. 
2. Select **Access Control (IAM)**. 
3. Click **+ Add** and select **Add role assignment**. *Add role assignment* screen appears. 
4. Select **Contributor** or **Reader** in the *Role* drop-down.  These should be available under  Privileged administrator roles tab.

> 📘 Note:
>
> *Contributor* role is required for subscriptions that will be onboarded with **Read-Write** option. If the subscription will be onboarded with **Reader**option, *Reader* role can be selected.

5. Ensure that the **Azure AD user, group, or service principal** option is selected in the *Assign access to* field. 
6. Search and select the app that was created earlier in the Select Members action – in this example “*Test Customer 1.App*” – in the *Select* field. 
7. Click **Save** button to assign the role. 

Once the role is assigned, it will be listed in the *Role Assignments* tab. 

8. Repeat the ***steps 3 to 7*** as specified above, but with **Resource Policy Contributor** selected in the *Role* drop-down and everything else remaining the same. This is required only if you intend to use the platform to create policies for your Azure subscription. 

> 📘 Note:
>
> The *Resource Policy Contributor* role assignment is required only if you intend to use the platform to create policies for your Azure subscription.

Once the role is assigned, it will be listed in the *Role Assignments* tab. 

Copy all these details and provide them while onboarding your Azure Subscription into the platform. 

## Step 6: Reservation Reader Role

> 🚧 Note:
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
>    <Image align="center" className="border" border={true} src="https://files.readme.io/edb9aa6-a2.png" />

The platform requires the **Reservation Reader** role for *Test Customer 1.App* in order to fetch the reserved instances in the subscription.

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

7. Search and select the app that was created earlier. In this example, we'll select **Test Customer 1.App** in the **Select** field.

8. Click the **Save** button to assign the role.

Copy all these details and provide them while onboarding your Azure Subscription into the platform.

## Step 7: Enable Savings Plan Reader Role

> 🚧 Note:
>
> You can skip this step if you don’t have any purchased savings plan in your subscription.

User Access administrator rights are required to grant RBAC roles to all savings plans in the tenant. To gain these rights, follow Elevate access steps.

1. Navigate to **Microsoft Enterprise ID > Properties** in Azure.

<Image align="center" className="border" border={true} src="https://files.readme.io/ba2233aa8cb77a592339527e9788a6ea7f1d9df902d4c252e37c562584615992-image.png" />

2. In the **Access Management for Azure** resources field, toggle the button to enable it.

<Image align="center" className="border" border={true} src="https://files.readme.io/27493b17ad2ecaab3ece37a2c556d6f2419d680f8f3f4aba5af213cd967b781d-image.png" />

The platform requires the **Savings Plan Reader** role for the Test Customer 1 App to fetch the savings plan details.

3. Navigate to **Savings Plans.**

<Image align="center" className="border" border={true} src="https://files.readme.io/acd06bb99ba87b69388cce5c675df042f0f1cb88e78abb86edc5e75a618d4da7-image.png" />

4. Click **Role Assignment.**
5. In the **Search** box, type **"Savings plan Reader"** and select it from the search result and then click **Next**.
6. Ensure that the **User, group**, or **service principal** option is selected in the **Assign access to** field.
7. **Search** and **select** the app that was created earlier.
8. Click the **Save** button to assign the role.

# Why are these Permissions Required?

The platform requires *Contributor* access to the following Service Providers. However, the account owner can restrict access to specific services that will only be managed through the platform. 

Following table explains the need for access to the service with the rationale: 

<Table align={["left","left","left","left","left"]}>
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

      <th>
        Remarks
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

      <td>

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

      <td>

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

      <td>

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

      <td>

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

      <td>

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

      <td>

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

      <td>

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

      <td>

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

      <td>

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

      <td>

      </td>
    </tr>
  </tbody>
</Table>

* **Preferable:** Access is not mandatory. However, some of the automation features will be not functional without the required access. You can exclude them for “*Assessment-Only*”. 
* **Optional:** Not mandatory, similar to that of Preferable, core features will continue to work. Some low-level actions will have an Impact. You can exclude them for “*Assessment-Only*”. 
* **Mandatory:** Non-negotiable, even to onboard account with read-only permissions (“*Assessment-Only*”), these access details would be needed. 

# Impact on the Azure Subscription

If you intend to use the platform for remediation and automation, it creates resources and applies some configurations in Azure while configuring these capabilities in the platform. 

### Alert Rules and Alert Actions:

Alert rules will be created when monitoring thresholds are configured as part of the *Operations – Alerts* module. 

A new alert action will be added to the created rules to invoke the platform notification webhook when threshold alert is triggered. 

### Azure Policy

The platform will create the Policy Definitions and Assignments based on the GuardRails you prefer to set-up for your Azure Subscription. 

### Security Center

The platform will enable the Free-tier or Standard Tier for the resources based on the security configurations. (Enabling Standard Tier has cost implications, please exercise caution during configuration). 

## Billing Impact Due to Onboarding

There is no billing impact as such in configuring your account with the platform until certain services are consumed through it. Following are the few areas where there might be cost implications. 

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
        N/A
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
        The platform does not create Dynamic Thresholds as part of account onboarding. However, you can configure through Operations template, if required.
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
        Standard Tier if opted will have higher cost impact.\
        *Refer[Azure pricing page](https://azure.microsoft.com/en-in/pricing/details/azure-defender/) for more details.*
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
        N/A
      </td>
    </tr>
  </tbody>
</Table>
