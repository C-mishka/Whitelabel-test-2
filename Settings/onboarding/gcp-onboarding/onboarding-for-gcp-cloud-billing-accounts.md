---
title: Onboarding for GCP Cloud Billing Accounts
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
> For more information on what these prerequisites are and how to address them, please refer to the [Pre-Onboarding for GCP Billing Accounts](doc:pre-onboarding-for-gcp-billing-accounts) user guide.

# Introduction

**GCP Cloud Billing Accounts** are cloud accounts used to pay for usage costs in Google Cloud projects. Billing Accounts are one of the types of GCP cloud accounts that can be onboarded in the platform.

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
> Before starting the onboarding process on the platform, make sure that you have followed and completed all the prerequisite steps in the GCP cloud portal. Refer to the [PRE-ONBOARDING](https://docs.corestack.io/docs/pre-onboarding-for-gcp-billing-accounts) user guides for more information on how to complete these steps.

# Onboarding a GCP Cloud Billing Account

Perform the following steps to onboard a GCP Cloud Billing Account:

Log in to the platform and on the left menu bar, go to **Settings > Onboard Accounts**.

<br />

<Image align="center" className="border" border={true} src="https://files.readme.io/381f7e8-l1.png" />

The **Onboard Cloud Accounts** starting page will appear. Here, users can select which cloud provider to onboard a new account for based on the available options.

<Image align="center" className="border" border={true} src="https://files.readme.io/58827b4-l74.png" />

> 📘 Note:
>
> Users can also use the **Dashboard** button in the upper right corner of the page to go directly to the **Account Governance Dashboard (Cloud Accounts)** as a shortcut.
>
> <Image align="center" className="border" border={true} src="https://files.readme.io/131d645-l3.png" />

## Select Onboarding Option

To start the onboarding process, hover over the **GCP** option under Public Cloud Providers, and an **Onboard** button should appear. Select **Onboard** to proceed.

<Image align="center" className="border" border={true} src="https://files.readme.io/b35572c-l95.png" />

## Select Cloud Account Type

The page for the first step of the onboarding workflow should appear – **GCP Cloud Account Type**. In this step, users must select the specific GCP cloud account type to onboard. You can select one of the following account types to be onboarded:

* **Cloud Billing Account** – Select to onboard a GCP Cloud Billing Account.
* **Linked Project Account**– Select to onboard a GCP Linked Project Account.
* **Parent Cloud Billing Account**– Select to onboard a GCP Parent Cloud Billing Account.

In this case, select **Cloud Billing Account**.

<Image align="center" className="border" border={true} src="https://files.readme.io/d88096c-l6.png" />

Click **Next**. The **Prerequisites** section appears.

## Prerequesites

In the **Select Cloud Account Scope** field, select one of the following options:

* **Tenant:** This scope allows the cloud account to be available only in the tenant it is onboarded to. This option is selected by default.
* **Account:** This scope allows the cloud account to be available in all tenants.

In the **Select Access Type** field, Read-Only is the only available option so it will be automatically selected:

* **Read-Only:** This option provides viewing access without the ability to make changes. 

In the **Select Product(s)** field, **FinOps** is the only available option to be accessible for this cloud account type so it will automatically be selected.

<Image align="center" className="border" border={true} src="https://files.readme.io/9efd9d4-l96.png" />

Click **Next**. The **Add & Validate Credentials** section appears.

## Add & Validate Credentials

In the **Select Authentication Protocol** field, you will have two options to select from:

* **Service Account** -- This option facilitates secure access to your Google Cloud resources by providing service account keys.
* **OAuth2** -- This option allows users to grant third-party applications secure access to their Google Cloud resources.

<Image align="center" className="border" border={true} src="https://files.readme.io/b057967-l97.png" />

### Service Account Option

If you select **Service Account**, fill in the following fields:

* Billing Account ID
* Bucket Name
* Dataset ID
* Project ID
* In the **Upload Credentials File (JSON)** field, click **Upload** and select a file to be uploaded.
* In the **Export Type** field, select either **Standard Export** or **Detailed Export**.

<Image align="center" className="border" border={true} src="https://files.readme.io/4f0f86b-l97.png" />

Once finished, click **Save & Validate**.

### OAuth2 Option

If you select **OAuth2**, fill in the following fields:

* Client ID
* Client Secret
* Redirect URI
* Authorization Code
* Billing Account ID
* Bucket Name
* Dataset ID
* Project ID
* In the **Export Type** field, select either **Standard Export** or **Detailed Export**.

<Image align="center" className="border" border={true} src="https://files.readme.io/8746f61-l98.png" />

Once finished, click **Save & Validate**

### Validation

If the validation is successful, then a success message will be displayed. 

If the validation fails, then an error message will be displayed along with an option for **View Log**. You can click **View Log** to view the error details and then click **Re-Validate** to retry the validation.

> 📘 Note:
>
> After the completion of successful validation, the **Save & Validate** button turns to **Re-Validate**. You can click **Re-Validate** to validate the account again.

Click **Next**. The **Basic Settings** section appears.

## Basic Settings

On the **Basic Settings** page, you’ll need to provide some basic details for the cloud account(s) being onboarded.

The following basic details can be provided on this page:

* **Account Name:** The GCP account name will be pre-filled. Based on your needs, you can modify the name as desired.
* **Currency:** Click the list to select a currency in which the billing data will be downloaded from the cloud provider.
* **Privacy Policy:** Select the checkbox to accept the terms and continue with the onboarding process.

<Image align="center" className="border" border={true} src="https://files.readme.io/acaf892-l124.png" />

<br />

> 📘 Note:
>
> The **Account Name** field should not exceed the maximum character limit of **50 characters** including special characters.

You can click **Next** to set up advanced settings or click **Finish** to complete the account onboarding. Please note that the step for configuring advanced settings is not mandatory and can be skipped.

If you click **Next**, then the **Advanced Settings** section will be displayed.

## Advanced Settings (Optional)

The **Advanced Settings** page is where users can make additional configurations of the cloud account being onboarded, like tags and governance settings. Again, this section is **optional** and can be completed later, if desired.

### Add/Import Cloud Account Tags

* In the **Add/Import Cloud Account Tags** section, do any of the following to fill in the tag details:\
  In the **Custom Tags** field:
  * In the **Key** box, type the tag key.
  * In the **Value** box, type the tag value.
  * Lastly, click **Add Tag**. The added tag appears below.

When you click **View Master Account/Tenant Tags**, the **Custom Tags** dialog box opens where you can select the required tags and click **Insert Selected Tags**. The selected tags will now show up for the account to be onboarded.

### Governance Configuration

In the **Governance Configuration** field, click **Edit** to configure the required settings. Refer to [Governance Configuration](https://docs.corestack.io/docs/onboarding-for-gcp-cloud-billing-accounts#governance-configuration-1) for detailed steps.

<Image align="center" className="border" border={true} src="https://files.readme.io/5af605b-l125.png" />

Click **Finish**.

The ***Onboarding Status*** dialog box appears that shows the progress of account onboarding. You can click **Go to the Dashboard** to return to the **Account Governance Dashboard**.

# Governance Configuration

The **Governance Configuration** page includes many sections where configurations can be made. You need to select the configuration you want to apply to your onboarded account. All the available configuration sections are explained below. Refer to the relevant configuration and follow the steps. These governance configurations can be made while onboarding the account or can be done post onboarding.

## FinOps

The configurations that can be done for FinOps are explained below.

> 🚧 Note:
>
> The **Sync Status** for **Reserved Instance Utilization** is not applicable to GCP.

### Cost Anomaly

<Image align="center" className="border" border={true} src="https://files.readme.io/d7eba44-l4.png" />

Perform the following steps to configure cost anomaly:

1. Expand the **Cost Anomaly** section.
2. Ensure that **Anomaly Detection Sensitivity** field is enabled (the slider is on the right side).
3. In the **Resource Category Sensitivity** box, the settings are applied by default. If you want to edit the default setting, add the sensitivity based on which anomaly would be detected.
4. In the **Notification** section, click **Configure**. The **Notifications Settings** dialog box appears.\
   a. 	Select the **Enable Notification** checkbox. The **Email Address**, **Webhook**, and **Microsoft Teams Webhook** fields are displayed.\
   b.	In the **Email Address** box, type the email address of the user(s) and click **Add**.\
   c.	In the **Webhook** box, type the webhook link(s) and click **Add**.\
   d.	In the **Microsoft Teams Webhook** box, type the URL(s) for Microsoft Teams Webhook and click **Add**.\
   e.	Click **Save & Apply**.
