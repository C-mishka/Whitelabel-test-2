---
title: Onboarding for GCP Linked Project Accounts
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: Settings
---
> ❗️ Please read first:
>
> Before proceeding with onboarding for this type of cloud account, you must ensure the required **pre-onboarding** steps have been completed first.
>
> For more information on what these prerequisites are and how to address them, please refer to the [Pre-Onboarding for GCP Linked Project Accounts](doc:pre-onboarding-for-gcp-linked-project-accounts) user guide.

# Introduction

A **GCP Linked Project Account** is an individual Google Cloud project that is associated with a billing account to manage its costs.  The linked project account allows the billing account to record and report the expenses incurred by that specific project, ensuring accurate financial tracking and resource management within the broader cloud infrastructure. 

The account onboarding process follows a step-by-step flow with five steps, described in the list below. Users must complete every step by filling in the appropriate details so that they can proceed to the next step.

The onboarding flow for GCP cloud accounts covers the following main steps:

1. **GCP Cloud Account Type:** Select the type of GCP cloud account that needs to be onboarded.
2. **Prerequisites:** Select the cloud account scope, access type, and product(s).
3. **Add & Validate Credentials:** Select the authentication type and provide the required GCP account credentials.
4. **Basic Settings:** Select and/or input the basic settings for the cloud account.
5. **Advanced Settings (optional):** This optional step allows users to add tags and set up any required governance configurations. Account governance configurations can also be done after the onboarding steps.

As users add all necessary details for each step in the onboarding flow, it will be marked as completed and no longer appears greyed out in the left sidebar.

Detailed onboarding steps are explained in the sections below.

> 📘 Note:
>
> Before starting the onboarding process on the platform, make sure that you have followed and completed all the prerequisite steps in the GCP cloud portal. Refer to the [PRE-ONBOARDING](https://docs.corestack.io/docs/pre-onboarding-for-gcp-linked-project-accounts) user guides for more information on how to complete these steps.

# Onboarding a GCP Linked Project Account

Perform the following steps to onboard a GCP Linked Project Account: 

Log in to the platform and on the left menu bar, go to **Settings > Onboard Accounts**.

<Image align="center" className="border" border={true} src="https://files.readme.io/381f7e8-l1.png" />

The **Onboard Cloud Accounts** starting page will appear. Here, users can select which cloud provider to onboard a new account for based on the available options.

<Image align="center" className="border" border={true} src="https://files.readme.io/7b3af1d-l2.png" />

> 📘 Note:
>
> Users can also use the **Dashboard** button in the upper right corner of the page to go directly to the **Account Governance Dashboard (Cloud Accounts)** as a shortcut.
>
> <Image align="center" className="border" border={true} src="https://files.readme.io/3f832df-l3.png" />

## Select Onboarding Option

To start the onboarding process, hover over the **GCP** option under Public Cloud Providers, and an **Onboard** button should appear. Select **Onboard** to proceed.

<Image align="center" className="border" border={true} src="https://files.readme.io/cf55a07-l15.png" />

## Select Cloud Account Type

The page for the first step of the onboarding workflow should appear – **GCP Cloud Account Type**. In this step, users must select the specific GCP cloud account type to onboard. You can select one of the following account types to be onboarded:

* **Cloud Billing Account** – Select to onboard a GCP Cloud Billing Account.
* **Linked Project Account**– Select to onboard a GCP Linked Project Account.
* **Parent Cloud Billing Account**– Select to onboard a GCP Parent Cloud Billing Account. 

In this case, select **Linked Project Account**. 

<Image align="center" className="border" border={true} src="https://files.readme.io/8c89f36-l16.png" />

Click **Next**. The **Prerequisites** section appears. 

## Prerequesites

In the **Select Cloud Account Scope** field, select one of the following options: 

* **Tenant:** This scope allows the cloud account to be available only in the tenant it is onboarded to. This option is selected by default.   
* **Account:** This scope allows the cloud account to be available in all tenants. 

In the **Select Access Type** field, select one of the following options: 

* **Read-Only:** This option provides viewing access without the ability to make changes. 
* **Read-Write:** This option allows the users to view, modify, and manage resources.

  <Image align="center" className="border" border={true} src="https://files.readme.io/e9751cf-l17.png" />

In the **Select Product(s)** field, select the products that will be accessible through this account. The available products are shown based on the product bundle that was chosen during the account master creation. For example, the *Governance* product bundle includes: **FinOps, SecOps**, and **CloudOps.**  

<Image align="center" className="border" border={true} src="https://files.readme.io/1c4e585-l18.png" />

Click **Next**. The **Add & Validate Credentials** section appears. 

## Add & Validate Credentials

In the **Select Authentication Protocol** field, you will have two options to select from:

* **Service Account** -- This option facilitates secure access to your Google Cloud resources by providing service account keys.
* **OAuth2** -- This option allows users to grant third-party applications secure access to their Google Cloud resources.

### Service Account Option

If you select **Service Account**, fill in the following fields: 

* **Project ID** 
* In the **Upload Credentials File (JSON)** field, click **Select File,** and select a JSON file to upload it. 

  <Image align="center" className="border" border={true} src="https://files.readme.io/301c12a-l19.png" />

Once finished, click **Save & Validate**.

### OAuth2 Option

If you select **OAuth2**, fill in the following fields: 

* **Client ID**
* **Client Secret** 
* **Redirect URI**
* **Authorization Code**
* **Project ID**

  <Image align="center" className="border" border={true} src="https://files.readme.io/67db905-l20.png" />

Once finished, click **Save & Validate**.

### Validation

If the validation is successful, then a success message will be displayed. 

If the validation fails, then an error message will be displayed along with an option for **View Log**. You can click **View Log** to view the error details and then click **Re-Validate** to retry the validation. 

> 📘 Note:
>
> After the completion of successful validation, the **Validate** button turns to **Re-Validate**. You can click **Re-Validate** to validate the account again.

Click **Next**. The **Basic Settings** section appears.

## Basic Settings

On the **Basic Settings** page, you’ll need to provide some basic details for the cloud account(s) being onboarded.

The following basic details can be provided on this page:

* In the **Account Name** box, the GCP account name will be pre-filled. Based on your needs, you can modify the name as desired. 
* In the **Currency** list, click to select a currency in which the billing data will be downloaded from the cloud provider. 
* Select the **Privacy Policy** checkbox to  accept the terms and continue with the onboarding process.

  <Image align="center" className="border" border={true} src="https://files.readme.io/d51cd25-l21.png" />

<br />

> 📘 Note:
>
> The **Account Name** field should not exceed the maximum character limit of 50 characters including special characters.

You can click **Next** to set up advanced settings or click **Finish** to complete the account onboarding. Please note that the step for configuring advanced settings is not mandatory and can be skipped. 

If you click **Next**, then the **Advanced Settings** section will be displayed.

## Advanced Settings (Optional)

The **Advanced Settings** page is where users can make additional configurations of the cloud account being onboarded, like tags and governance settings. Again, this section is **optional** and can be completed later, if desired.

### Add/Import Cloud Account Tags

In the **Add/Import Cloud Account Tags** section, do any of the following to fill in the tag details:\
In the **Custom Tags** field:

* In the **Key** box, type the tag key.
* In the **Value** box, type the tag value.
* Lastly, click **Add Tag**. The added tag appears below.

When you click **View Master Account/Tenant Tags**, the **Custom Tags** dialog box opens where you can select the required tags and click **Insert Selected Tags**. The selected tags will now show up for the account to be onboarded.

### Governance Configuration

In the **Governance Configuration** field, click **Edit** to configure the required settings. Refer to [Governance Configuration](https://docs.corestack.io/docs/onboarding-for-gcp-linked-project-accounts#governance-configuration-1) for detailed steps. 

<Image align="center" className="border" border={true} src="https://files.readme.io/4e3dd4e-l22.png" />

Click **Finish**. 

The ***Onboarding Status*** dialog box appears that shows the progress of account onboarding. You can click **Go to the Dashboard** to return to the **Account Governance Dashboard.** 

# Governance Configuration

The Governance Configuration page includes many sections where configurations can be made. You need to select the configuration you want to apply to your onboarded account. All the available configuration sections are explained below. Refer to the relevant configuration and follow the steps. These governance configurations can be made while onboarding the account or can be done post onboarding. 

## FinOps

The configurations that can be done for FinOps are explained below. 

> 🚧 Note:
>
> The Sync Status for **Reserved Instance Utilization** is not applicable to GCP.

### Cost Anomaly

<Image align="center" className="border" border={true} src="https://files.readme.io/d7eba44-l4.png" />

Perform the following steps to configure cost anomaly: 

1. Expand the **Cost Anomaly** section. 
2. Ensure that **Anomaly Detection Sensitivity** field is enabled (the slider is on the right side). 
3. In the **Resource Category Sensitivity** box, the settings are applied by default. If you want to edit the default setting, add the sensitivity based on which anomaly would be detected. 
4. In the **Notification** section, click **Configure**. The **Notifications Settings** dialog box appears. 

   1. Select the **Enable Notification** checkbox. The **Email Address, Webhook,** and **Microsoft Teams Webhook** fields are displayed. 
   2. In the **Email Address** box, type the email address of the user(s) and click **Add**. 
   3. In the **Webhook** box, type the webhook link(s) and click **Add**. 
   4. In the **Microsoft Teams Webhook b**ox, type the URL(s) for Microsoft Teams Webhook and click **Add.** 
   5. Click **Save & Apply**.

## SecOps

The configurations that can be done for SecOps are explained below. 

### Threat Management

<Image align="center" className="border" border={true} src="https://files.readme.io/c00ce7b-threat-management-config.png" />

To make configuration for threat detection, perform the following steps: 

1. Click to expand the **Threat Management** section. 
2. Enable the following fields:\ <br />
   * In the **Event Threat Detection** field, move slider towards right to enable this field. 
   * In the **Container Threat Detection** field, move slider towards right to enable this field. 
3. Click **Save**. 

To configure notifications related to threat management, perform the following steps: 

1. In the **Notification** section, click **Configure**. The **Notifications Settings** dialog box appears. 
2. Select the **Enable Notification** checkbox. The **Email Address, Webhook,** and **Microsoft Teams Webhook** fields are displayed. 
3. In the **Email Addres**s box, type the email address of the user(s) and click **Add**. 
4. In the **Webhook** box, type the webhook link(s) and click **Add**. 
5. In the **Microsoft Teams Webhook** box, type the URL(s) for Microsoft Teams Webhook and click **Add**. 
6. Click **Save & Apply**. 

### Vulnerability Assessments

<Image align="center" className="border" border={true} src="https://files.readme.io/508e22a-vulnerability-assessments-config.png" />

To make configuration for vulnerability assessments, perform the following steps: 

1. Click to expand the **Vulnerability Assessments** section. 
2. Enable the following fields: 
   * In the **Security Health Analytics** field, move slider towards right to enable this field. 
   * In the **Web Security Scanner** field, move slider towards right to enable this field. 
3. Click **Save**. 

To configure notifications for Vulnerability Assessments, perform the following: 

1. Click to expand the section, and then click **Configure**. The **Notifications Settings** dialog box appears. 
2. Select the **Enable Notification c**heckbox. The **Email Address, Webhook**, and **Microsoft Teams Webhook** fields are displayed. 
3. In the **Email Address** box, type the email address of the user(s) and click **Add**. 
4. In the **Webhook** box, type the webhook link(s) and click **Add**. 
5. In the **Microsoft Teams Webhook** box, type the URL(s) for Microsoft Teams Webhook and click **Add**. 
6. Click **Save & Apply**.

## CloudOps

The configurations that can be done for CloudOps are explained below.

### Activity

<Image align="center" className="border" border={true} src="https://files.readme.io/83b974c3f5b3df12607dac55d6877f182d2a0e853ac737ed7ba31de36e4b56ea-a12.png" />

Perform the following steps to configure activity log for an account:

1. Expand the **Activity** feature. In the **Activity Log Configuration** section, click **Configure**.
2. In the **Sink Router Name** box, type an appropriate sink router name.
3. In the **Topic Name** box, type an appropriate name.
4. In the **Subscription Name** box, type the name of the subscription.
5. Select the **Apply Default Template** checkbox to apply default template for activities to monitor your GCP logging setup.
6. Click **Validate**.
7. After the validation is complete, click **Save & Exit**.

To configure notifications for activity:

1. In the **Notification** section, click **Configure**. The **Notifications Settings** dialog box appears.
2. Select the **Enable Notification** checkbox. The **Email Address, Webhook**, and **Microsoft Teams Webhook** fields are displayed.
3. In the **Email Address** box, type the email address of the user(s) and click **Add**.
4. In the **Webhook** box, type the webhook link(s) and click **Add**.
5. In the **Microsoft Teams Webhook** box, type the URL(s) for Microsoft Teams Webhook and click **Add**.
6. Click **Save & Apply**.

## Assessments

The configurations that can be done for Assessments are explained below. 

### Assessments Functionality

<Image align="center" className="border" border={true} src="https://files.readme.io/b53eae6-a1.png" />

When a cloud account is onboarded, users can configure the **auto-assessment functionality** based on their requirements. Users can choose to either **enable or disable** the option for auto-assessment while an account is being onboarded (as part of account governance configurations). By default, the option to run an auto-assessment is **disabled**. 

If a user disables the option for auto-assessment, no assessment will be triggered on the onboarded account. If a user enables the setting, it will be triggered automatically on the onboarded account.   

If a cloud account is onboarded with auto-assessment disabled at first, but later the auto-assessment option is enabled, then the assessment will proceed to be triggered for that account.  

* If the auto-assessment option is already enabled, users can disable it before the auto-assessment gets triggered.  
* If the auto-assessment option is enabled and then the assessment is triggered, then after that point it cannot be disabled. 

To enable auto assessments: 

1. Expand the **Assessments Functionality** section. 
2. In the **Trigger Auto Assessment** field, move the slider to right to enable it. 
3. Click **Save**.

## Shared Functionality and Integrated Tools

The configurations that can be done for *Shared Functionality and Integrated Tools* (common across all products) are explained below.

### Policy Engine

<Image align="center" className="border" border={true} src="https://files.readme.io/8c5a94e-policy-engine-gonfig.png" />

To configure the policy engine for an account, perform the following steps: 

1. Expand the **Policy Engine** section. 
2. In the **Policy Engine** list, click to select the policy engine for the account and click **Ok**. 
3. Click **Save**.

### Monitoring

<Image align="center" className="border" border={true} src="https://files.readme.io/32ba333-monitoring-config.png" />

To configure monitoring of accounts, perform the following: 

1. Expand the **Monitoring** section. 
2. In the **Metric Data Collection Interval** field, select the frequency in which the metric data needs to be collected and click **Save**. The available options are **24 Hours (Daily), 8 Hours Once**, and **4 Hours Once**. 
3. Click **Save**. 

To enable alerts, click **Enable Alerts** and to delete alert configuration, click **Delete**. To apply default template to monitor CloudWatch setup, select the **Apply Default Template** checkbox. 

To configure notifications for monitoring alerts, perform the following: 

1. Click to expand the section, and then click **Configure**. The **Notifications Settings** dialog box appears. 
2. Select the **Enable Notification** checkbox. The **Email Address, Webhook,** and **Microsoft Teams Webhook** fields are displayed. 
3. In the **Email Address** box, type the email address of the user(s) and click **Add**. 
4. In the **Webhook** box, type the webhook link(s) and click **Add**. 
5. In the **Microsoft Teams Webhook** box, type the URL(s) for Microsoft Teams Webhook and click **Add**. 
6. Click **Save & Apply.**
