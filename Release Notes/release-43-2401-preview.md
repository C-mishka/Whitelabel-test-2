---
title: Release 4.3 (2401) Preview
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: Release Notes
---
> 🚧 Note:
>
> This document covers most of the upcoming Features and Enhancements in 4.3 -- essentially, the pre-release notes.
>
> Please note that the final release notes may include more details, so please be sure to check that later once the full and final release arrives.

# Core:

## Account Governance Dashboard and Enhancements

* The **Account Governance** landing page and dashboard has been majorly re-designed to improve the user experience and add a slew of additional functionalities, as described below.
  * This page also now includes Cloud Providers and Integrated Tools as sub-menus.
* **Unified Status & Governance Settings Page** – Find all status and governance settings conveniently located in one unified page:
  * **Cloud Account Onboarding Status:** Track the onboarding status of a cloud account and get insights on failures, as well as access to help docs to fix any reported issues.
  * **Feature Status:** Stay informed about the statuses of different product-level features once onboarding is completed.
  * **Processing Status & Re-run:** Monitor the processing status and re-run tasks as needed for optimal performance.
  * **Governance Configuration Settings:** Easily configure governance settings to meet your specific requirements.
* **Intuitive New UI with Cloud Provider Tabs, Insights Cards, and Enhanced Table View**
  * Implemented a re-designed user interface and access to only specific cloud provider tabs when onboarding respective cloud accounts for more efficient navigation and a seamless user experience.
  * Insights Cards provide call-to-action filters, facilitating streamlined data visualization in the Account Governance dashboard.
  * The enhanced table view will provide updated fields for comprehensive cloud account management with dynamic query filters:
    * **Dynamic Query Filter:** Easily filter data dynamically with our query filter feature.
    * **Custom Tags Option:** Tailor your experience with customizable tags.

## New Cloud Account Onboarding Flows

* **Cloud Account Onboarding Step-by-Step Flow:**
  * Introduced a new step-by-step flow to guide users through the cloud account onboarding journey, facilitating easy navigation between pages.
* **New cloud account onboarding flows have been created for the following cloud account types:**
  * AWS Management Account
  * AWS Member Account
  * Azure Enterprise Agreement Account
  * Azure Microsoft Partner Agreement (CSP Direct) Account
  * Azure Subscription Account
  * GCP Cloud Billing Account
  * GCP Linked Project Account
  * GCP Parent Billing Account
  * OCI Tenancy
* **Enhanced Governance Configuration:**
  * Improved governance configuration settings to offer greater flexibility and control.
* **Prerequisites Page for Access Permissions:**
  * Implemented a dedicated Prerequisites page/step as part of the new cloud account onboarding flow to offer comprehensive guidance on setting up the right access permissions as per user requirements.
  * This page enhances clarity and ensures users have the necessary access permissions configured correctly before proceeding further.
* **Auto-Populated Cloud Account Name:**
  * Cloud account names/aliases are automatically populated from the cloud provider side, reducing manual entry and ensuring accuracy.
* **Optional Additional Settings:**
  * Made certain settings optional, allowing users to expedite the onboarding process by defaulting or configuring fields after cloud account onboarding.
  * This flexibility accelerates the onboarding process while still providing users with the option to fine-tune settings as needed.

## Integrated Tools Dashboard and Onboarding

* Users can now onboard integrated tools under **Settings (Settings > Integrated Tools).**
* The **Integrated Tools** dashboard, which displays onboarded integrated tool accounts, has had a major re-design and is now located under the **Account Governance** dashboard page **(Governance > Account Governance > Integrated Tools).**
* The new Integrated Tools dashboard features the following noteworthy changes:
  * Enhanced UI to improve user experience.
  * New onboarding flows added for tool accounts.
  * Two tabs for Managed Accounts and Tools Dashboard, which display an overview of all onboarded tool accounts and tool-specific dashboard views, respectively.

## Integrated Tool Options Available

* The following integrated tools will be **available to onboard** as part of phase one in release 4.3 - 2401:

| Tool Group                   | Tool Name                                                    | Tool Version        |
| :--------------------------- | :----------------------------------------------------------- | :------------------ |
| **ITSM**                     | ServiceNow - Configuration\_Management & Incident Management | Washington DC       |
| **ITSM**                     | Zoho ServiceDesk                                             | Support any version |
| **Configuration Management** | Azure\_Devops                                                | Support any version |
| **Monitoring**               | Azure\_Security\_Graph                                       | Support any version |
| **Monitoring**               | Azure\_Sentinel                                              | Support any version |
| **Monitoring**               | App\_Insights                                                | Support any version |
| **Source Code Management**   | GitHub                                                       | Support any version |
| **Vulnerability Assessment** | Tenable\_Nessus                                              | Support any version |

* The following integrated tools will be **deprecated** as part of release 4.3 - 2401:

| Tool Group                   | Tool Name         |
| :--------------------------- | :---------------- |
| **Application**              | SkypeForBusiness  |
| **Application**              | Canvas-LMS        |
| **Baremetal**                | Cobbler           |
| **Configuration Management** | Chef              |
| **Monitoring**               | sFlow-RT          |
| **Monitoring**               | CloudFlare        |
| **Monitoring**               | Hyperic\_HQ       |
| **Monitoring**               | PRTG              |
| **Monitoring**               | Anomaly\_Detector |
| **NFV**                      | Vyatta\_vRouter   |
| **Patch Management**         | Spacewalk         |
| **SDN**                      | OpenDayLight      |

## Product Bundles

* Updated product bundles are included in this release with the following products included:

| New Bundle Name | Products Included                     |
| :-------------- | :------------------------------------ |
| **FinOps**      | FinOps                                |
| **SecOps**      | SecOps                                |
| **Assessment**  | Assessment                            |
| **Governance**  | FinOps, SecOps, CloudOps              |
| **Governance+** | FinOps, SecOps, CloudOps, Assessments |

## Role Template Details

* There are some existing roles that have been migrated to equivalent roles or new roles. Refer to the following list for details:

| Existing Roles                | New Roles                    |
| :---------------------------- | :--------------------------- |
| **Cost Admin**                | FinOps Admin                 |
| **Ops Member**                | CloudOps Member              |
| **Finance**                   | FinOps Practitioner          |
| **Finance Member**            | FinOps Practitioner          |
| **FinOps Engg Lead**          | FinOps Practitioner          |
| **FinOps Executive**          | FinOps Practitioner          |
| **FinOps IT Finance Manager** | FinOps Practitioner          |
| **FinOps Procurement**        | FinOps Practitioner          |
| **FinOps Product Owner**      | FinOps Practitioner          |
| **Partner Service Member**    | FinOps Partner Service Admin |
| **Security Lite**             | SecOps Lite                  |
| **FinOps Lite Contributor**   | FinOps Lite                  |
| **Ops Admin**                 | CloudOps Admin               |

## Tag Governance Enhancements

* Users with different roles can now create baselines.
* Role-based view/edit actions are available for baselines.
* Support added for partial posture generation. Users can trigger partial posture generation based on their role and permissions.

## Tag Governance – Support for Additional GCP Resource Types

* Support for the following GCP resource types has been added in Tag Governance:
  * Cloud DNS
  * VPC
  * Memory Store
  * File Store
  * Cloud Deployment Manager
  * Cloud Composer
  * Artifact Registry
  * Storage Disks
  * Logging
  * Certificate Authority Service
  * Cloud Healthcare API
  * Cloud Key Management Service
  * Dataproc
  * Data Fusion

## Account Info Page Updates:

* On the Account page under the Settings menu option, users can now view basic account info for the logged in user, including two new fields:
  * **Product Bundle** – Displays the product bundle that the Account Master has been created for.
  * **Product(s)** – Displays the product(s) that the bundle offers.

## Share Report Feature Enhancement in Analytics Report

* While sharing analytics reports, users can now apply additional account filters while sending the email. This will help provide granular details.
* The recipient of the report with applied filters will only see the restricted data.
* The recipient of the report will be able to change data in the filters (filter is enabled).
* UX improvements have been made to align with the platform’s new design system to provide a better user experience.

## Share View Feature in Analytics Report

* Users can share a report view via an email by entering email address(es). This will enable broader access to customized insights from views without requiring them to create it again for all users.
* The recipient of the report with a view applied will only see the restricted data.
* The recipient of the report will not be able to change data in the filters (filter is disabled).

## RBAC – View and Read

* Moving forward, users will not see the View option displayed in the actions for role policies, instead they will only see Read as the sole option which will provide them an option to read and view the pages.

## Cloud Account Offboarding

* Users can delete the account completely from the platform if the account is no longer required.
* When an account is in Inactive state, data processing is stopped for such accounts.
* The Delete action moves the data to archived state and the transient or temp data associated to the account will be hard deleted.

## Email Address Configuration Post Onboarding

* New users will have to manually configure the email notifications section to receive notifications.
* Existing users will receive email notifications for their cloud accounts without having to manually configure it in the notifications section.

## Sync Logs for ServiceNow CMDB

* Users can now view sync log details after enabling CMDB for ServiceNow integrations (sync logs will be enabled by default).
* The CMDB sync logs can be used for trace-back and troubleshooting purposes.

## CMDB – Configuration Export

* To configure resources under the resource hierarchy, users can use the export option and then use external APIs to configure the CMDB. This is an interim solution and will save the tedious effort of configuring resources.

## Incidents for Different Assignment Groups

* While onboarding ServiceNow accounts, mapping of incidents for assignment groups can be made based on Cloud Provider, Product Category, Resource Type, and Resource.
* After the configuration is made for an assignment group, users can reconfigure the same mapping for other resources, excluding the resources that were configured earlier.
* Users can edit, view, and delete the saved attributes.

## Dynamic Field Value for Incident Integration

* Dynamic field mapping to be supported while integrating incidents with ServiceNow.
* While creating an incident, the configuration item CMDB Sys ID can be mapped with an alarm in the resource location and involves mapping of resource to Compute Engine, BigQuery, etc.

## CMDB – Additional Support

* All the CMDB support details related to GCP services are available now.
* Multiple Alarms Suppression
* Users can now suppress alerts from native tools by disabling alert configuration rules, preventing the creation of any ITSM tickets.

## Mismatch in Inventory and Tagging Governance

* The resource count mismatch between Inventory and Tagging Governance has been fixed for AWS, Azure, and GCP cloud providers.

## Azure Bastions Service Integration

* Added Azure Bastions service integration for the following:
  * Inventory
  * Alerts
  * Activity
  * Management Actions
  * Tagging Governance
  * Utilization Metrics
  * Relationship Enabled

## Enabling Sync Log for CMDB

* Users can now set log levels and view sync log details for ServiceNow integrations.
* The CMDB sync logs can be used for trace-back and troubleshooting purposes.

## Deprecated Items:

Support for the following Core items is being deprecated as part of release 4.3 – 2401.

* Operations > Anomaly Detector
* Resource > Tags

## Planned Supported Items:

The following Core items are planned to be supported in future releases, but not release 4.3-2401.

* AWS Gov Cloud support for cloud account onboarding
* Azure China support for cloud account onboarding
* Azure Government support for cloud account onboarding
* VMware support for cloud account onboarding
* Bulk cloud account onboarding via Excel
* The following integrated tool types:
  * JIRA\_DataCenter
  * Prometheus
  * Newrelic
  * AppDynamics
  * Qualys
  * JIRA\_ServiceDesk

# FinOps:

## FinOps Maturity Assessment Name Change

* To eliminate the risk of overlap and avoid confusion with Assessments reports created by executing best practices and controls, the report name FinOps Maturity Assessment – Detailed has been changed to **FinOps Governance Review - Detailed** and the report name FinOps Maturity Assessment - Executive Summary has been changed to **FinOps Governance Review – Executive Summary**.

## Consolidated Charges with Markup Report Name Change

* To more accurately reflect the capabilities of this report, the report name Consolidated Charges with Markup Report has been changed to **Consolidated Charges with Markup/Discount Report.**

### Daily Cost Report Enhancements

* Updated the visualization of the cost data in Azure, AWS, GCP, and OCI Daily Cost Reports.
* After selecting the tenant, the bar chart will now show the aggregated amount of all the cloud account(s) vertically.
* Dates will be visible for the period being selected.

## Monthly Cost by Cloud Account Report Enhancements

* Added up to one year of data visibility (based on data availability) as an option in the report (previously only 6 months data was available).
* Added a monthly spend cost trend option at the tenant level.
* If an AWS management account is selected, the report will now only show the cost of that management account’s resources.
* Scheduling is now enabled for this report, with “Months” as the dynamic variable and the following options available for users to select from:
  * Current Month
  * Previous Month
  * Last 6 Months
  * Last 12 Months
* Introduced Markup Slicer to differentiate the cost between markup & Unblended.

## Multi-Cloud Cost Trend Report Enhancement

* The Multi-Cloud Cost Trend Report has been updated to display the top 5 Product Categories along with actual cost over the last two months as comparison, instead of the top 15 Product Categories and an aggregated cost amount.

## Remediation Feature Control through RBAC

* Remediation RBAC has been cleaned up for consistency; Remediation actions for Cost Optimization recommendations and Budget actions are only available for certain admin roles.
  * All other roles can view the remediations and submit them for approval to an integrated ITSM tool.

## New and/or Updated FinOps User Roles

* As part of RBAC cleanup, user role names have been added/updated for FinOps. Refer to the table for a list of the available roles.

| Role Title                       | Description                                                                   |
| :------------------------------- | :---------------------------------------------------------------------------- |
| **Account Admn**                 | Complete access to all functions including user & roles management.           |
| **FinOps Admin**                 | Access to all FinOps functions.                                               |
| **Consumer**                     | Access to manage SSO related actions.                                         |
| **Delegation Admin**             | Access to delegate FinOps functions to other users.                           |
| **FinOps Lite Contributor**      | Minimal access to enable FinOps functions.                                    |
| **FinOps Partner Service Admin** | Full access to CSP and EA management functions.                               |
| **FinOps Practitioner**          | Access to manage and enable FinOps functions.                                 |
| **Provider Admin**               | Access to provide FinOps based functions to other users to govern and manage. |
| **Tenant Admin**                 | Full access to tenant management functions.                                   |
| **FinOps Reader**                | Read-only access to all product pages with respect to FinOps modules.         |

## Deprecated Items:

No FinOps items are being deprecated as part of release 4.3 – 2401.

## Planned Support Items:

The following items are planned to be supported in future releases, but not release 4.3-2401.

* 3-Month forecast for Posture pages.

# SecOps:

## New Role: SecOps Lite

* The SecOps Lite role will be available for SecOps, Governance, and Governance+  bundles.
* Users with the SecOps Lite role can access the following modules:
  * Account Governance (for onboarding accounts)
  * Security Posture
  * Security Dashboard

## New/Updated SecOps User Roles

* As part of RBAC cleanup, user role names have been added/updated for SecOps (Security + Compliance). Refer to the table for a list of the available roles.

| Role Title            | Description                                                                                  |
| :-------------------- | :------------------------------------------------------------------------------------------- |
| **Compliance Admin**  | Full access to all compliance management functions.                                          |
| **Compliance Member** | Access to manage compliance management functions                                             |
| **Account Admin**     | Complete access to all functions including user & roles management.                          |
| **SecOps Admin**      | Access to all SecOps functions. This is a combination of Security Admin and Compliance Admin |
| **Consumer**          | Access to manage SSO related actions.                                                        |
| **Delegation Admin**  | Access to delegate SecOps functions to other users.                                          |
| **Provider Admin**    | Access to provide SecOps based functions to other users to govern and manage.                |
| **Tenant Admin**      | Full access to tenant management functions.                                                  |
| **Security Admin**    | Full access to all security management functions.                                            |
| **SecOps Lite**       | Minimal access to enable SecOps functions.                                                   |
| **Security Member**   | Access to manage security management functions.                                              |
| **SecOps Reader**     | Read-only access to all product pages with respect to SecOps modules.                        |

## Compliance Notification Integration

* Users can configure notifications for cloud accounts.
* Post-completion of Compliance assessment execution of any global standard for that cloud account, a notification will be triggered for the configured email/webhook on the summary of the execution.

## Compliance Schedule Enhancements

* Compliance Schedule now has filters for Cloud Account, Compliance Standard, and Recurrence.
* Search now lists all the columns displayed, including Schedule Name, Compliance Standard, Cloud Account, and Recurrence.

## Compliance Assessment Report by Region Enhancements

* Added **Region** field to filter violated resources.
* If a policy has resources in the region with violations, then that policy is violated for that region, and if a control has at least one policy violated, then the control is violated. This can help provide the Compliance Status of a cloud account at a region level.

## Deprecated Items:

Support for the following SecOps items is being deprecated as part of release 4.3 – 2401:

* Compliance Control Analytics Report.

# CloudOps:

## Additional Scope Option for Monitoring and Alerts

* New scope added for AWS and Azure clouds that can be used while creating or updating templates. For AWS, the option **Region**, and for Azure, the option **Resource Group** have been added newly.
  * If the user marks region scope template as default, then for any newly discovered resources under the selected cloud account, this takes the highest priority.
  * If the metrics are differentiated through tags, then users can prioritize the metrics based on tags.
* Cloud account template with region/resource group and tag-based combination takes the highest priority. Refer to the following list that shows the order of precedence:
  * Cloud account template with region/resource group
  * Cloud account tag based templates
  * Cloud account template
  * Tenant based template with tag
  * Tenant based template without tag
  * Account based template with tag
  * Account based template without tag

## Custom Metrics for CloudWatch Agent

* Users can now edit custom metrics for resources that are already available within the system, rather than having to delete and re-create them to apply custom metrics.
  * Existing metrics can also be edited to include new resources.
* If the resources of custom metrics need to be synced immediately and users cannot wait for the auto-sync to happen (once every 12 hours), then a manual sync option is also now available. Manual sync can be triggered by users to sync the new resources.

## JSON Format Support for Terraform

* Users now have the choice to choose from .JSON (.json) or Terraform (.tf) format to save and commit their Terraform template parameters.

## New/Updated CloudOps Roles

* As part of RBAC cleanup, user role names have been added/updated for CloudOps. Refer to the table for a list of the available roles.

| Role Title           | Description                                                                    |
| :------------------- | :----------------------------------------------------------------------------- |
| **Account Admin**    | Complete access to all functions including user & roles management.            |
| **CloudOps Admin**   | Access to all CloudOps functions.                                              |
| **Consumer**         | Access to manage SSO related actions.                                          |
| **Delegation Admin** | Access to delegate CloudOps functions to other users.                          |
| **Provider Admin**   | Access to provide CloudOps based function to other users to govern and manage. |
| **Tenant Admin**     | Full access to tenant management functions.                                    |
| **CloudOps Member**  | Access to manage cloud operations management functions.                        |
| **CloudOps Reader**  | Read-only access to all product pages with respect to CloudOps modules.        |

## RDS Event Notification Support

* RDS event subscription is supported for:
  * DB\_Cluster
  * Parameter\_Groups
  * DB\_Snapshots
  * DBClusterSnapshot
  * DB\_SecurityGroups

## Monitoring Template Status

* Users can now view accurate metric statistics for the selected monitoring template.

## Azure Service Health Monitoring

* ·Monitoring and alert notifications, along with ServiceNow incidents through the platform, are available for integration for all Azure health services.

## Added Tag filter for Azure Inventory Reports

* Added a Tag filter to some Azure Inventory reports, allowing users to select specific, managed, or unmanaged cloud inventory resources based on the defined tags and gain greater flexibility in customizing views based on their specific requirements. The following reports now have the Tag filter available:
  * Azure Utilization Based on Metrics
  * Azure Resource Health
  * Azure Newly Added Resource

## New Report – Deleted Resource Report

* Added a new Deleted Resource Report that shows the data of deleted cloud resource for the selected cloud account(s).

## Deprecated Items

Support for the following CloudOps items is being deprecated as part of release 4.3 – 2401.

* Anomaly Detector and its related functionalities.
* Chef, Puppet and Ansible options for Scripts.
* Self Service and its related functionalities.

# Assessments:

## UX Design Updates

* UX improvements have been applied to align with the platform’s new design system in order to provide a better user experience.

## Assessment Filter for List Workload and List Assessment Pages

* Users can apply and save filters as **Views** that are applied on a particular page.
* Users can select the saved views to load the filters with ease. Filters are specific to user and tenant context so each user can have their own views saved for the same page.

## Support for Remediation

* Users can initiate remediation for policy violations for the policies executed as part of Assessments. This is currently supported for Governance and Governance+ bundles.

## Azure Well-Architected Framework Support

* Assessments will support the Azure Well-Architected Framework (November 2023 update).

## Add AWS Partner ID

* Users will now be able to update AWS Partner ID while creating an Assessment and can sync with AWS.

## Configurable Auto-Assessment (For Onboarding)

* Users will have an option to trigger auto-assessments as part of the Account Governance settings during cloud account onboarding **only** if the configuration is enabled by them.
* By default, the configuration to trigger auto-assessments after cloud accounts are onboarded is always disabled.

## New/Updated Assessments Roles

* As part of RBAC cleanup, user role names have been added/updated for Assessments. Refer to the table for a list of the available roles.

| Role Title              | Description                                                                       |
| :---------------------- | :-------------------------------------------------------------------------------- |
| **Account Admin**       | Complete access to all functions including user & roles management.               |
| **Assessment Admin**    | Full access to assessment trigger and reports visibility.                         |
| **Consumer**            | Access to manage SSO related actions.                                             |
| **Delegation Admin**    | Access to delegate Assessment functions to other users.                           |
| **Provider Admin**      | Access to provide Assessment based functions to other users to govern and manage. |
| **Tenant Admin**        | Full access to tenant management functions.                                       |
| **Assessment Member**   | Access to read and manage assessment reports with limited access.                 |
| **Assessment Reader**   | Read-only access to Assessment reports.                                           |
| **Assessment Approver** | Able to approve and manage Assessment reports.                                    |
| **Workload Owner**      | Access to setup and manage workloads.                                             |

## Deprecated Items:

No Assessments items are being deprecated as part of release 4.3 – 2401
