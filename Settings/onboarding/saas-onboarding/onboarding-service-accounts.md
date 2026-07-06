---
title: Onboarding All Service Account
excerpt: >-
  This onboarding user guide is explained using an example of an Anthropic AI
  Service Account within Test Customer 1.
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: Settings
---
# Introduction

Test Customer 1’s governed onboarding flow enables organizations to centrally track, ingest, and govern costs from external SaaS providers (AI services, data providers, and other tools). It offers a guided, cloud-agnostic onboarding wizard to define provider accounts, validate secure cloud storage, and upload standardized cost reports. Once onboarded, external costs are integrated into Test Customer 1’s FinOps capabilities—providing unified visibility, consistent governance, accurate cost allocation, and improved financial control across both cloud and third-party spend.

Onboarding steps for the following account types are same, so the onboarding process is explained using an Anthropic account as an example. Follow the detailed steps explained in this guide to proceed with onboarding of your selection of account type -- **OpenAI, Anthropic, Snowflake, DataBricks, DataDog, Splunk, CircleCI, Elastic, MicrosoftTeams, SalesForceSalesCloud, DropBox, Okta, NewRelic, Dynatrace**, and **Grafana**.

# Onboarding Steps

### 1. Navigate to Governance

On the left navigation pane, click **Governance**. There are two places on the left menu bar from where onboarding can be initiated. This is one of the options.

### 2. Open Account Governance

Click **Account Governance**.

### 3. Access AI Services

Click **AI Services** to view and manage AI-related accounts.

<Callout icon="📘" theme="info">
  **Note:** To view and manage data services-related accounts, click **Data Services**, or to view and manage other services/collaboration tools accounts, click **Other Services** on the left menu.
</Callout>

![Access AI Services](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2Fi9XEnwrE2kiXsgXUR3a1Bp_doc.png?alt=media\&token=60860d42-43c8-47a7-b5cf-7ba4dcb62355)

### 4. Click Onboard AI Services

To start the onboarding process, click **Onboard AI Services**.

<Callout icon="📘" theme="info">
  **Note:** To onboard a data services account, you will get the option **Onboard Data Services** and to onboard a custom tool account/collaborative tool account, you will get the option **Onboard Other Services**.
</Callout>

![Click Onboard AI Services](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FdGn28UL5vwAp7Bqzq19YbM_doc.png?alt=media\&token=15098156-1f76-459d-af4d-f678a1f5b9f9)

### 5. Click Onboard

Hover the mouse pointer over **Anthropic** and click **Onboard**.

If you want to onboard any other AI Services/Data Services/Other Services account, then hover the mouse pointer over that specific account type and proceed with the onboarding.

![Click Onboard](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FrSUGu4cFsxMTaNpGu23xra_doc.png?alt=media\&token=7e27ba70-bc61-49d3-a7a6-068e09156f16)

### 6. Alternative Way: Open Settings Menu

The alternative way to start the onboarding process is to go to the **Settings** menu.

### 7. Click Onboard Accounts.

Click **Onboard Accounts**.

![Click Onboard Accounts.](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FkWnaUMQqMZthZvWnMLTHt9_doc.png?alt=media\&token=3aaf3e4e-dd0f-48a4-9492-a5ebe0a6a6ff)

### 8. Select AI Services Option

On the left panel, click **AI Services** to view the list of AI service accounts available for onboarding. You can click to select the option **Other Services** or **Data Services**, based on the type of account you want to onboard.

### 9. Click Onboard

Hover the mouse pointer over **Anthropic** and click **Onboard**. The onboarding steps after this remains the same, irrespective of which menu you started the onboarding process.

![Click Onboard](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FtsfdShnBaSSDHJTDZrumra_doc.png?alt=media\&token=95440e69-f3bb-42c2-95b7-0db70d1ba4c2)

### 10. Prerequisites

In the **Prerequisites** step, the product **FinOps** is selected by default.

### 11. Click Next

Click **Next** to proceed to the next step.

### 12. Enter Account Name

In the **Account Name** box, the account name is pre-populated and you can change it as per need.

### 13. Enter Account Description

In the **Description** text box, enter the account description.

### 14. Continue to Next Step

Click **Next** to go to the next step.

### 15. Cloud Account Onboarded with Product Checkbox Enabled

If the **Cloud Account Onboarded with Product** checkbox is selected, then the following fields need to be filled:

* In the **Cloud Account** drop-down list, click to select a cloud account.
* In the **Storage Bucket** drop-down list, click to select an option.
* In the **File Path** box, enter the storage path.
* Click **Save & Validate**.

<Callout icon="📘" theme="info">
  **Tip:** Users must upload CSV files to an AWS S3 bucket using a specific folder hierarchy -- **_Name of the folder/Year folder/Month folder/Upload CSV file for the month_**.

  For example: **_OpenAI/2025/01/usage.csv_**
</Callout>

![Cloud Account Onboarded with Product Checkbox Enabled](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2Fi73zHSGWGADo1EWStuqt5y_doc.png?alt=media\&token=78bfed52-9ac5-426d-8dd1-8b52d5a92161)

### 16. Cloud Account Onboarded with Product Checkbox Not Selected

If the **Cloud Account Onboarded with Product** checkbox is not selected, then select either **Assume Role** or **Access Key**.

![Cloud Account Onboarded with Product Checkbox Not Selected](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2F6a1BTL26Mwo7SEsvaYDA1S_doc.png?alt=media\&token=826be684-540b-48d2-891a-87c664e31536)

### 17. Fill Details for Assume Role

If the authentication protocol is selected as **Assume Role**, then fill the following fields and click **Save & Validate**:

* Role ARN
* External ID
* MFA Enabled: Select either True or False
* Storage Bucket
* File Path

### 18. Fill Details for Access Key

If the authentication protocol is selected as **Access Key**, then fill the following fields and click **Save & Validate**:

* Access Key
* Secret Key
* Storage Bucket
* File Path

### 19. Click Finish

Click **Finish** to complete the onboarding process.

### 20. View AI Services Accounts

View the **AI Services Accounts** page that shows the onboarded account. Users can view the account details in these columns -- **Name, Tool Name, Account Status, Onboarded By, Created Date, Credential Status**, and **Actions**.

# Additional Actions on Account

### View or Hide Filter

Click the **Filter** icon to view or hide the **ADD+** filter. You can use **ADD+** to add custom filter and view specific details.

![View or Hide Filter](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FuQjzJNmhHiy7SMpnpPw8jS_doc.png?alt=media\&token=100f54db-c210-4307-82cd-f237c12efe52)

In this case, select the option **Credential Status**.

![Select Credential Status](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2F486RjsjbFSDpfMhh8G3ZmX_doc.png?alt=media\&token=43b45a80-c8bd-4d47-9721-a0dee7e0eab7)

After that, click the drop-down and select values for the filter. The account details will be filtered and displayed as per the selected options.

![Select Values for the Filter](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FkDrVZ8TA9hrA1VquasVWBr_doc.png?alt=media\&token=06463922-4948-4712-9f1d-ebece7f9465c)

### Download Account Details

Click the **Download** icon to download account details.

![Download Account Details](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2F4RiM2CQ8ZfNWRecrj3Rh5U_doc.png?alt=media\&token=bd2911a9-e4d7-47d2-b7fc-a9e35fb3fd21)

### Search Details

To find any specific account-related details, use the **Search** box.

# Select an Action

To take action on an account, click the ellipses and select an action. Users can take any of these actions -- **View, Edit, Deactivate**, and **Delete**.

* Click the ellipses and select **View** to see the AI service account details for the selected account. You can view the **Details** tab to go through the account details and view the **FinOps** tab to go through the product details.
* Click the ellipses and select the **Edit** action. You can edit the relevant fields and click **Finish**.
* Click the ellipses and select the **Deactivate** action to disable the selected AI service account. A dialog box appears, where you can select **Yes** to deactivate the account, else click **No**.
* Click the ellipses and select the **Delete** action to remove the AI service account from the platform. A dialog box appears, where you can select **Yes** to delete the account, else click **No**.

![Select an Action](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FnxrTABu3zV5Jot4CcAV1Hd_doc.png?alt=media\&token=c15d8ae2-5a4c-4b63-8ffe-7ce2b57a423f)

<br />
