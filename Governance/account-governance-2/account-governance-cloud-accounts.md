---
title: Cloud Accounts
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
  uri: Governance
---
# Introduction

The platform offers a comprehensive dashboard for **Account Governance**, facilitating easy management of cloud accounts and integrated tool across various cloud providers and account types. **This user guide focuses primarily on the cloud accounts dashboard.**

The Account Governance dashboard provides an overview of onboarded cloud accounts, allowing users to access key details about their cloud accounts and perform additional actions like fixing invalid credentials, activating/deactivating accounts, improving cost governance, and more.

Users can drill down into each of their cloud account from the Account Governance dashboard to view important metadata and the statuses of all related product features, such as cost anomaly detection, security incidents, and more. This helps users understand which features are working, degraded, or inactive, and for what reasons – and provides options for addressing issues or changing configurations when relevant.

This provides users with a centralized viewpoint of the overall health of their onboarded cloud accounts, where they can easily make any necessary configurations as well as identify and address any issues as they come up.

# Navigating to Account Governance for Cloud Accounts

To access the Account Governance page, on the left menu bar, click Governance > Account Governance > Cloud Accounts.

<Image align="center" border={true} src="https://files.readme.io/9375d2c-image.png" className="border" />

# Account Governance Dashboard Overview (Cloud Accounts)

The **Account Governance > Cloud Accounts** dashboard displays key details for all your cloud accounts onboarded to the platform, based on the tenant view that is selected. If no cloud accounts have been onboarded yet, the page won’t show any information and provides an option to onboard a new cloud account.

Users can switch tenants to view summaries of their onboarded accounts across different cloud providers, and can also take advantage of various functionalities like search, bulk actions, filters, column customization, and data download to benefit from enhanced usability and efficiency.

## Viewing Accounts by Cloud Provider

Users can use the **Account Governance** dashboard screen to view summaries of onboarded accounts for different cloud providers like AWS, Azure, GCP, and OCI. The detailed view presents account-specific details in a tabular format, including account name, ID, access type, onboarding status, and more. To view the account details, click the tab corresponding to the cloud provider for which you would like to view details.

The tab of the respective cloud providers will show as per the cloud account onboarded in the platform: **AWS, Azure, GCP, and OCI.**

<Image align="center" border={true} src="https://files.readme.io/f0bf4d1-image.png" className="border" />

Once you’ve selected a cloud provider tab, you can also select the specific account type to view more complete details. You can view the overall summary for each cloud account type in the insights card on the top of the screen, followed by the more detailed view in the table below it.

<Image align="center" border={true} src="https://files.readme.io/d3cf1cf-image.png" className="border" />

For example, for AWS Member Accounts, the insights card on the top of the screen displays the following:

* **Accounts with Invalid Credentials:** Shows how many onboarded accounts have invalid access credentials. You can click **Fix It** to show a filtered view of accounts with invalid credentials in the table.
* **Deactivated Accounts:** Shows how many onboarded accounts are deactivated. You can click **Reactivate** to show a filtered view of deactivated accounts in the table.
* **Not Onboarded Accounts:** Shows how many accounts are not completely onboarded yet but are detected by the platform. You can click **Onboard** to show a filtered view of non-onboarded cloud accounts in the table.
* **Active and Governed Accounts:** Shows how many active and governed accounts are available in the platform. You can click **View** to show a filtered view of these cloud accounts in the table.

> 🚧 **Note**:
>
> Similar insight card options are available for the other cloud providers.
>
> Additionally, insight cards referring to **Azure Government** cloud accounts will have a “**Gov**” tag visible on it to differentiate from Azure Global cloud accounts.

## Viewing Cloud Account Details

The **table view** on the Account Governance dashboard page shows the full details for different onboarded cloud account types. Each row corresponds to an account, and the columns cover specific details such as _Name, ID, Status, Onboarding Date_, and more.

<Image align="center" border={true} src="https://files.readme.io/20dc0d9-image.png" className="border" />

Descriptions for the table columns are explained below.

<Table>
  <thead>
    <tr>
      <th>
        **Column Name**
      </th>

      <th>
        **Description**
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        **Cloud Account Name**
      </td>

      <td>
        This shows the cloud account name.
      </td>
    </tr>

    <tr>
      <td>
        **Cloud Account ID**
      </td>

      <td>
        This shows the cloud account ID pulled from the cloud provider.
      </td>
    </tr>

    <tr>
      <td>
        **Access Type**
      </td>

      <td>
        This shows the type of access, such as Read-Only, Read-Write, etc. If you click on any access type, then you can view the Onboarding Permissions page with pillar-wise details related to your account.
      </td>
    </tr>

    <tr>
      <td>
        **Onboarding Status**
      </td>

      <td>
        This shows the status of onboarding, such as Onboard (i.e. Not Onboarded), Onboarded, In-progress, etc. You can click the link in this column to learn more about the onboarding status details for that account.
      </td>
    </tr>

    <tr>
      <td>
        **Cloud Account Status**
      </td>

      <td>
        This shows the cloud account status, such as Active, Deactivated, N/A (this cloud account status shows up for accounts that are not onboarded), etc.
      </td>
    </tr>

    <tr>
      <td>
        **Credential Status**
      </td>

      <td>
        This shows the credential status of the cloud account, such as – **Valid, Invalid, In Progress,** etc. 

        * **Valid**: Account credentials are validated.
        * **Invalid**: Account credentials are not valid.
        * **In Progress**: Account credentials are being added and after the background processes are complete, the status will change to **Valid**. It may take a few minutes for the credential status to update.
        * **Expiry**: Account credentials have expired.
      </td>
    </tr>

    <tr>
      <td>
        **Product List**
      </td>

      <td>
        This shows the platform products associated with the account, such as **FinOps, SecOps**, etc.
      </td>
    </tr>

    <tr>
      <td>
        **Cloud Account Scope**
      </td>

      <td>
        This shows the scope of the cloud account.
      </td>
    </tr>

    <tr>
      <td>
        **Onboarded to Tenant**
      </td>

      <td>
        This shows the tenant name under which the account was onboarded.
      </td>
    </tr>

    <tr>
      <td>
        **Onboarded By**
      </td>

      <td>
        This shows the name of the user who onboarded the account.
      </td>
    </tr>

    <tr>
      <td>
        **Onboarded Date**
      </td>

      <td>
        This shows the date when the account was onboarded.
      </td>
    </tr>

    <tr>
      <td>
        **Actions**
      </td>

      <td>
        You can click the **three vertical dots** corresponding to an account and take any of the following actions:

        * *View:**Select this option to view the account details.  This will take you to the**Cloud Account Status** screen. Here users can view all the details related to an account in four sections: _Cloud, Prerequisites, Credentials,_ and _Basic Settings_. You can also view the product-specific tabs that were selected during onboarding and view details about permissions, process status, and the governance configuration options. The governance configurations can be changed from here anytime.

        * *Edit:** Select this option to edit the account details after the onboarding process is complete for an account. This will allow you to update any step/field that was part of onboarding an account. You will also have options to edit account governance settings.

        * *Deactivate:**Select this option to deactivate an account. A dialog box appears, and you need to select**Yes/No** to proceed.

        * *Trigger FinOps Governance Report:**Select this option to generate the FinOps Governance Report. A dialog box appears, and you need to select**Yes/No** to proceed.

        * *Change Access Type: **Select this option to change the_Read-Only_ access type to _Read-Write_ access type. When users select this option, a dialog box appears where the user must type “**Yes**” in the box that appears and then click**Yes**.  
          Note that the access type change can be done only for active accounts that have the access type as _Read-Only_. After the access type is changed to _Read-Write_, it cannot be changed back to _Read-Only._\

        * *Delete:**Select this option to delete the account. A dialog box appears, and you need to select**Yes/No** to proceed. |
      </td>
    </tr>
  </tbody>
</Table>

> 📘 Note:
>
> The field names in the Account Governance dashboard view will vary based on the cloud provider, but actions that can be taken on the account remain the same for all cloud providers. The table above lists the column names that are common for all cloud providers.

## Onboarding Cloud Accounts

You can use the **Onboard Now** option on the top-right corner of the screen as a shortcut to onboard new cloud accounts.

<Image align="center" border={true} src="https://files.readme.io/95124a8-image.png" className="border" />

Selecting **Onboard Now** will take users to the starting page for onboarding a new cloud account (_Settings > Onboard Accounts_). Users onboarding an account must follow step-by-step instructions and fill in the correct details to complete the process.

**For a full walkthrough of the cloud account onboarding process and how to complete it for different cloud providers, please refer to the below user guides:**

* [AWS Onboarding](doc:aws-onboarding)
* [Azure Onboarding](doc:azure-onboarding)
* [GCP Onboarding](doc:gcp-onboarding)
* [OCI Onboarding](doc:oci-onboarding)

# Tenant Views

Users can switch between **tenant views** for different cloud providers to view summaries of all the onboarded cloud accounts for a specific tenant. Selecting the **All** tenants drop-down option allows users to view cloud accounts across all the tenants they have access to.

<Image align="center" border={true} src="https://files.readme.io/7c3af21-image.png" className="border" />

For Account Admins and Tenant Admins, the global Tenant view option is applicable. With this option, whichever tenant is selected will be retained to show across different modules, sections, and pages you navigate to.

> 🚧 Note:
>
> When using the Global Tenant Filter to select the All tenants option on the Account Governance page, please be aware that this will disable the Onboard Now button. This is to help ensure that each new cloud account can only be onboarded into one specific tenant at a time.

> 📘 Note:
>
> * You can use the **search** box to search for an account on the Account Governance dashboard.
> * You can select multiple cloud account(s) and use the **Bulk Action** drop-down list to take any relevant actions such as, **Activate, Deactivate,** and **Delete** on all selected accounts.
> * You can use the **Filter** icon (on the right side of the dashboard) to view the **ADD+** option. To apply a filter click ADD+, select an option, and apply any value(s). You can select multiple options to view specific account details in the dashboard.
> * You can use the **Table Column Selector** icon (located at the bottom-right corner of the screen) to select/deselect the columns to be displayed on the dashboard. In the Table Column Selector dialog box, you can also organize the order of columns by dragging and dropping the column names. The column name on the top of the list appears as the first column in the dashboard and the other columns follow the order of arrangement done in Table Column Selector. After making the column settings, be sure to click **Save**. You can also click **Reset** to clear all the existing settings.
> * You can use the **Download** icon to download a copy of the account details (.csv format).

# Cloud Account Status & Configurations View

Users can also access the **Cloud Account Status & Configurations** view for any onboarded cloud accounts from the Account Governance Dashboard, where they can view account details and configure/review advanced settings for the product features associated with a cloud account.

You can access the Cloud Account Status & Configurations page view by selecting the three vertical dots under the Actions column for any onboarded cloud account listed in the table view, then select **View**.

<Image align="center" border={true} src="https://files.readme.io/36aa8d7-image.png" className="border" />

**For a full walkthrough of the Cloud Account Status & Configurations page view and the cloud account governance configurations options available in it, please refer to the[Cloud Account Status & Configurations Dashboard](doc:cloud-account-status-configurations-dashboard) user guide.**
