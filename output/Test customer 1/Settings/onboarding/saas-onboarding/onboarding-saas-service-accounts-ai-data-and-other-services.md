---
title: Onboarding SaaS Service Accounts (AI, Data, and Other Services)
deprecated: false
hidden: true
metadata:
  robots: index
category:
  uri: Settings
---
## Introduction

Test Customer 1's SaaS Service Account Onboarding enables organizations to bring external SaaS provider costs — such as AI services, data platforms, and collaboration tools — into Test Customer 1 for unified FinOps management. Once onboarded, these accounts integrate with Test Customer 1's cost dashboards, budget tracking, and anomaly detection, giving you a single view of both cloud and third-party spend. This guide is for **FinOps Account Admins** and **FinOps Admins** who need to onboard and manage SaaS service accounts. The feature is available in the **FinOps** module under **Governance > Account Governance**.

<Callout icon="📘" theme="info">
  **Note:** The onboarding process is the same for all supported SaaS account types: **OpenAI, Anthropic, Snowflake, DataBricks, DataDog, Splunk, CircleCI, Elastic, MicrosoftTeams, SalesForceSalesCloud, DropBox, Okta, NewRelic, Dynatrace**, and **Grafana**. This guide uses an Anthropic account as the example throughout.
</Callout>

## Prerequisites

Before you begin, ensure the following:

* **Role:** You have the **FinOps Account Admin** or **FinOps Admin** role assigned in Test Customer 1. [VERIFY: Confirm exact role required for SaaS account onboarding]
* **Cloud account:** You have an AWS cloud account already onboarded in Test Customer 1 with an accessible S3 bucket (required if using the **Cloud Account Onboarded with Product** option).
* **Cost file:** You have a CSV cost report from your SaaS provider ready to upload. Files must be placed in an S3 bucket using this folder hierarchy: `<ServiceName>/<Year>/<Month>/<filename>.csv`. For example: `Anthropic/2025/01/usage.csv`.
* **Credentials:** If not using an existing cloud account, you have either an **IAM Role ARN + External ID** (for Assume Role) or an **Access Key + Secret Key** (for Access Key authentication) ready.
* **Access:** You can navigate to **Governance > Account Governance** or **Settings > Onboard Accounts** in the Test Customer 1 UI.

## Onboarding a SaaS Service Account

You can start the onboarding process from two places in the Test Customer 1 UI. Both paths lead to the same onboarding wizard — choose whichever is more convenient.

### Option A: Start from the Governance Menu

#### Step 1: Navigate to Governance

On the left navigation pane, click **Governance**.

#### Step 2: Open Account Governance

Click **Account Governance**. The Account Governance page opens.

#### Step 3: Select the Account Category

Click the category that matches the account type you are onboarding:

* **AI Services** — for OpenAI, Anthropic, and similar AI providers.
* **Data Services** — for Snowflake, DataBricks, DataDog, and similar data platforms.
* **Other Services** — for MicrosoftTeams, SalesForce, Dropbox, and similar collaboration or business tools.

  ![Test Customer 1 Account Governance page showing AI Services, Data Services, and Other Services options](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2Fi9XEnwrE2kiXsgXUR3a1Bp_doc.png?alt=media\&token=60860d42-43c8-47a7-b5cf-7ba4dcb62355)
* **Result:** The list of available accounts for that category is displayed.

#### Step 4: Click Onboard

Click the **Onboard AI Services** (or **Onboard Data Services** / **Onboard Other Services**) button.

![Onboard AI Services button on the Account Governance page](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FdGn28UL5vwAp7Bqzq19YbM_doc.png?alt=media\&token=15098156-1f76-459d-af4d-f678a1f5b9f9)

#### Step 5: Select the Service Provider

Hover over the service provider you want to onboard (for example, **Anthropic**) and click **Onboard**.

![Service provider selection showing Anthropic with Onboard button highlighted](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FrSUGu4cFsxMTaNpGu23xra_doc.png?alt=media\&token=7e27ba70-bc61-49d3-a7a6-068e09156f16)

**Result:** The onboarding wizard opens. Continue from [Configuring Account Details](#configuring-account-details)  below.

***

### Option B: Start from the Settings Menu

#### Step 1: Open the Settings Menu

On the left navigation pane, click **Settings**.

#### Step 2: Click Onboard Accounts

Click **Onboard Accounts**.

![Test Customer 1 Settings menu with Onboard Accounts option highlighted](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FkWnaUMQqMZthZvWnMLTHt9_doc.png?alt=media\&token=3aaf3e4e-dd0f-48a4-9492-a5ebe0a6a6ff)

#### Step 3: Select the Account Category

On the left panel, click the category that matches the account you are onboarding: **AI Services**, **Data Services**, or **Other Services**.

<Image align="center" border={true} src="https://files.readme.io/f5355c907ee36315f511e6dfe833cb9a081df3f1b36a26b3d846935f144dadef-b1.png" className="border" />

**Result:** The list of available providers for that category is displayed.

#### Step 4: Select the Service Provider

Hover over the service provider you want to onboard (for example, **Anthropic**) and click **Onboard**.

![Service provider selection showing Anthropic with Onboard button highlighted](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FtsfdShnBaSSDHJTDZrumra_doc.png?alt=media\&token=95440e69-f3bb-42c2-95b7-0db70d1ba4c2)

**Result:** The onboarding wizard opens. Continue with the steps below.

***

### Configuring Account Details

The following steps apply regardless of which entry point you used to start the onboarding wizard.

#### Step 1: Review Prerequisites

On the **Prerequisites** step of the wizard, the **FinOps** product is selected by default. Review the information displayed.

<Image align="center" border={true} src="https://files.readme.io/c599b09d229d7cd3d55f137c174bcdae0ecee9a92f328496aad428fc2770d729-b2.png" className="border" />

#### Step 2: Proceed to Account Details

Click **Next**. The **Account Details** step opens.

#### Step 3: Enter Account Name

In the **Account Name** field, the name is pre-populated based on the selected provider. Edit the name if needed to match your organization's naming convention.

<Image align="center" border={true} src="https://files.readme.io/65486c2258fa02e1ae6e394af7019e3501e6519f4fd5fcf9e56055f9ef4f61b9-b3.png" className="border" />

#### Step 4: Enter Account Description

In the **Description** field, enter a short description for this account. The description helps other users identify the purpose of the account.

#### Step 5: Proceed to Storage Configuration

Click **Next**. The **Storage** configuration step opens.

#### Step 6: Configure Storage

Choose one of the two storage configuration options based on whether you have an existing cloud account onboarded in Test Customer 1.

**If you have an existing cloud account (Cloud Account Onboarded with Product checkbox selected):**

Select the **Cloud Account Onboarded with Product** checkbox and fill in the following fields:

* **Cloud Account:** Select the cloud account from the dropdown.
* **Storage Bucket:** Select the S3 bucket from the dropdown.
* **File Path:** Enter the folder path within the bucket where your cost CSV files are stored.
* Click **Save & Validate**.

  ![Storage configuration form with Cloud Account Onboarded with Product checkbox selected and fields filled](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2Fi73zHSGWGADo1EWStuqt5y_doc.png?alt=media\&token=78bfed52-9ac5-426d-8dd1-8b52d5a92161)

  <Callout icon="📘" theme="info">
    **Tip:** Upload your CSV files to the S3 bucket using this folder hierarchy: `<ServiceName>/<Year>/<Month>/<filename>.csv`. For example: `Anthropic/2025/01/usage.csv`.
  </Callout>

**If you do not have an existing cloud account (Cloud Account Onboarded with Product checkbox not selected):**

Leave the **Cloud Account Onboarded with Product** checkbox unselected and choose an authentication method: **Assume Role** or **Access Key**.

![Storage configuration form with Cloud Account Onboarded with Product checkbox not selected and authentication options visible](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2F6a1BTL26Mwo7SEsvaYDA1S_doc.png?alt=media\&token=826be684-540b-48d2-891a-87c664e31536)

**For Assume Role**, fill in:

* **Role ARN**
* **External ID**
* **MFA Enabled:** Select **True** or **False**
* **Storage Bucket**
* **File Path**

**For Access Key**, fill in:

* **Access Key**
* **Secret Key**
* **Storage Bucket**
* **File Path**

Click **Save & Validate**.

**Result:** Test Customer 1 validates the credentials and storage path. If validation succeeds, the fields are confirmed and you can proceed.

#### Step 7: Complete Onboarding

Click **Finish**.

**Result:** The onboarding wizard closes and the account appears in the **AI Services Accounts** list (or the equivalent list for Data Services or Other Services). The list displays: **Name, Tool Name, Account Status, Onboarded By, Created Date, Credential Status**, and **Actions**.

***

## Managing Onboarded Accounts

After onboarding, you can view, search, filter, and manage your SaaS service accounts from the Account Governance page.

### Filtering Accounts

Click the **Filter** icon to show or hide the filter panel. Click **ADD+** to add a custom filter.

![Filter icon and ADD+ button on the AI Services Accounts list page](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2FuQjzJNmhHiy7SMpnpPw8jS_doc.png?alt=media\&token=100f54db-c210-4307-82cd-f237c12efe52)

For example, select **Credential Status** as the filter field, then select the values you want to filter by from the dropdown. The account list updates to show only accounts matching the selected criteria.

![Credential Status selected as a filter with dropdown values visible](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2F486RjsjbFSDpfMhh8G3ZmX_doc.png?alt=media\&token=43b45a80-c8bd-4d47-9721-a0dee7e0eab7)

### Searching for an Account

Use the **Search** box at the top of the account list to find a specific account by name or tool name.

### Downloading Account Details

Click the **Download** icon to export the account list as a file.

![Download icon on the AI Services Accounts list page](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FqQizQT3EBBxRVnNEqD8LW3%2F4RiM2CQ8ZfNWRecrj3Rh5U_doc.png?alt=media\&token=bd2911a9-e4d7-47d2-b7fc-a9e35fb3fd21)

### Taking Actions on an Account

Click the ellipsis (**...**) icon next to an account to see the available actions.

<Image align="center" alt="Ellipsis menu open on an account row showing View, Edit, Deactivate, and Delete options" border={true} src="https://files.readme.io/2f4e9607bf25d7f86f7b337319243d45f1891b12880e098db5cec3f990ddbb91-b4.png" className="border" />

**View:** Select **View** to open the account details. Use the **Details** tab to see account information and the **FinOps** tab to see product-level details.

**Edit:** Select **Edit** to modify the account details. Update the relevant fields and click **Finish** to save.

**Deactivate:** Select **Deactivate** to disable the account. A confirmation dialog appears. Click **Yes** to deactivate or **No** to cancel.

**Delete:** Select **Delete** to permanently remove the account from Test Customer 1. A confirmation dialog appears. Click **Yes** to delete or **No** to cancel.

<Callout icon="📘" theme="info">
  **Note:** Deleting an account removes it from Test Customer 1 but does not affect data already stored in your S3 bucket.
</Callout>

***

## Frequently Asked Questions

### Q: Can I use this same onboarding process for all supported SaaS account types?

Yes. The onboarding wizard and configuration steps are identical for all supported SaaS providers: OpenAI, Anthropic, Snowflake, DataBricks, DataDog, Splunk, CircleCI, Elastic, MicrosoftTeams, SalesForceSalesCloud, DropBox, Okta, NewRelic, Dynatrace, and Grafana. Simply select the appropriate provider in Step 5 of the wizard.

### Q: What is the difference between Assume Role and Access Key authentication?

**Assume Role** uses an IAM role and is the recommended approach for AWS environments where cross-account access via roles is preferred. It requires a Role ARN, External ID, and optionally an MFA configuration. **Access Key** uses a static AWS Access Key and Secret Key pair. Assume Role is generally more secure because credentials are not stored as static keys.

### Q: What CSV format is required for the cost file?

Test Customer 1 requires cost files to be uploaded to your S3 bucket in CSV format, organized using this folder hierarchy: `<ServiceName>/<Year>/<Month>/<filename>.csv`. For example: `Anthropic/2025/01/usage.csv`.

### Q: How long does it take for cost data to appear in the FinOps dashboard after onboarding?

After a successful onboarding and validation, cost data typically becomes visible in the FinOps dashboard within 24–48 hours, depending on the volume of data and ingestion processing. [VERIFY: Confirm the actual expected data visibility delay for SaaS accounts]

### Q: Can I onboard the same SaaS provider more than once?

Yes. You can onboard multiple accounts of the same provider type — for example, two separate Snowflake accounts for different teams or cost centers. Each onboarded account is tracked independently in the account list with its own name, credential status, and cost data.

***

## Troubleshooting

### Save & Validate fails after entering storage credentials

**Cause:** Test Customer 1 cannot connect to the specified S3 bucket. This is usually caused by incorrect credentials, insufficient IAM permissions on the role or access key, or an incorrect file path.

**Solution:**

1. Verify that the **Role ARN** or **Access Key** is correct and has not expired or been revoked.
2. Confirm that the IAM role or access key has the following S3 permissions on the target bucket: `s3:GetObject`, `s3:ListBucket`.
3. Verify that the **File Path** matches the exact folder path where your CSV files are stored in the bucket.
4. Click **Save & Validate** again.

If the issue persists, contact Test Customer 1 support with the account name, cloud account ID, S3 bucket name, file path, and the exact error message returned.

***

### Credential Status shows as Invalid after onboarding

**Cause:** The credentials provided during onboarding have been rotated, revoked, or the IAM role's trust policy has changed since the account was onboarded.

**Solution:**

1. Click the ellipsis (**...**) next to the affected account and select **Edit**.
2. Navigate to the storage configuration step.
3. Re-enter or update the credentials (Role ARN, Access Key, or both).
4. Click **Save & Validate** to revalidate the credentials.
5. Click **Finish** to save.

**Result:** The Credential Status updates to **Valid** once the new credentials are successfully verified.

***

### Cost data is not appearing in the FinOps dashboard after onboarding

**Cause:** Cost data ingestion may be delayed, or the CSV files in the S3 bucket may not match the expected folder structure or format.

**Solution:**

1. Confirm that the CSV files in your S3 bucket follow the required folder hierarchy: `<ServiceName>/<Year>/<Month>/<filename>.csv`.
2. Verify that the files contain data for the expected time period and are not empty.
3. Wait 24–48 hours for initial data ingestion to complete. [VERIFY: Confirm expected ingestion delay]
4. If data still does not appear, navigate to **Governance > Account Governance**, click the ellipsis on the account, and select **View** to check the **FinOps** tab for any error messages.

If no data appears after 48 hours and the files are correctly formatted, contact Test Customer 1 support with: the account name, S3 bucket name, file path, a sample CSV file, and the date the account was onboarded.

<br />
