---
title: Compliance Standards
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
  uri: SecOps
---
# Overview

The platform supports a growing list of industry-specific regulatory compliance standards and industry benchmark standards relevant to modern corporations across various sectors. Keeping pace with regulatory compliance is a core part of our commitment to deliver industry-leading cloud governance technology with unrivalled ease-of-use in today's complex tech landscape.

Each compliance standard contains various controls or rules that represent guidelines that need to be followed by an organization in order for their resources to comply with industry standards.

# Compliance Standards Supported by the Platform

Within the platform, [SecOps](doc:secops-overview) offers a rich repository of 1600+ policies (guardrails) mapped to various compliance standards.

Assessing once is all that's required to measure your compliance posture against multiple industry **standards**, **regulations**, and **best practices** relevant to your organization from the lists below.

## Standards

## Platform Compliance

The platform itself complies with the following standards:

|                                                                                                                                                                                                           |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Platform Abstracted Cloud Compliance Controls                                                                                                                                                             |
| [AC3](https://www.corestack.io/blog/assure-100-cloud-compliance-with-abstracted-cloud-compliance-controls-ac3/) - Abstracted Cloud Compliance Controls – This includes the platform's internal standards. |
| [CIS AWS 2.0](https://www.cisecurity.org/benchmark/amazon_web_services) - Center for Internet Security Amazon Web Services Foundations 2.0                                                                |
| [CIS AWS 3.0](https://www.cisecurity.org/benchmark/amazon_web_services) - Center for Internet Security Amazon Web Services Foundations 3.0                                                                |
| [CIS AWS 5.0](https://www.cisecurity.org/benchmark/amazon_web_services) - Center for Internet Security Amazon Web Services Foundations 5.0                                                                |
| [CIS AWS 6.0](https://www.cisecurity.org/benchmark/amazon_web_services) - Center for Internet Security Amazon Web Services Foundations 6.0                                                                |
| [CIS Azure (2.0)](https://www.cisecurity.org/benchmark/azure) - Center for Internet Security Microsoft Azure Foundations Security Benchmark 2.0                                                           |
| [CIS Azure (2.1)](https://www.cisecurity.org/benchmark/azure) - Center for Internet Security Microsoft Azure Foundations Security Benchmark 2.1                                                           |
| [CIS Azure (4.0)](https://www.cisecurity.org/benchmark/azure) - Center for Internet Security Microsoft Azure Foundations Security Benchmark 4.0                                                           |
| [CIS Azure (5.0)](https://www.cisecurity.org/benchmark/azure) - Center for Internet Security Microsoft Azure Foundations Security Benchmark 5.0                                                           |
| [CIS OCI 2.0](https://www.cisecurity.org/benchmark/oracle_cloud) - Center for Internet Security Oracle Cloud Foundations Security Benchmark 2.0                                                           |
| [CIS OCI 3.0](https://www.cisecurity.org/benchmark/oracle_cloud) - Center for Internet Security Oracle Cloud Foundations Security Benchmark 3.0                                                           |
| [CIS Oracle Cloud](https://www.cisecurity.org/insights/blog/new-cis-foundations-benchmark-for-oracle-cloud) - Center for Internet Security Oracle Cloud Foundations Security Benchmark                    |
| [CIS GCP 3.0](https://www.cisecurity.org/benchmark/google_cloud_computing_platform) - Center for Internet Security Google Cloud Foundations Security Benchmark 3.0                                        |
| [CIS GCP 4.0](https://www.cisecurity.org/benchmark/google_cloud_computing_platform) - Center for Internet Security Google Cloud Foundations Security Benchmark 4.0                                        |
| [GCP CAF](https://cloud.google.com/adoption-framework) - Google Cloud Platform Cloud Adoption Framework                                                                                                   |
| [CIS Kubernetes 1.23](https://www.cisecurity.org/benchmark/kubernetes) - Center for Internet Security’s Benchmark for Kubernetes version 1.23                                                             |
| [FedRAMP Moderate](https://www.fedramp.gov/understanding-baselines-and-impact-levels/) - Federal Risk and Authorization Management Program, Moderate                                                      |
| [FedRAMP High](https://www.fedramp.gov/understanding-baselines-and-impact-levels/) - Federal Risk and Authorization Management Program, High                                                              |
| [GDPR](https://gdpr-info.eu/) - General Data Protection Regulation                                                                                                                                        |
| [HIPAA](https://www.hhs.gov/hipaa/index.html) - Health Insurance Portability and Accountability Act (HIPAA)                                                                                               |
| [ISO/IEC 27000-1](https://www.iso.org/isoiec-27001-information-security.html) - Information Technology, Security Techniques, Information Security Management Systems                                      |
| [ISO/IEC 27017](https://www.iso.org/standard/43757.html) - International Standard Organization Security controls for Cloud Services                                                                       |
| [NIST 800-171](https://csrc.nist.gov/pubs/sp/800/171/r2/upd1/final) - National Institute of Standards and Technology                                                                                      |
| [NIST SP 800-53 Rev. 4](https://csrc.nist.gov/publications/detail/sp/800-53/rev-4/archive/2015-01-22) - National Institute of Standards and Technology, Revision 4                                        |
| [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) - National Institute of Standards and Technology Revision 5                                                      |
| [PCI DSS v4.0](https://www.pcisecuritystandards.org/) - Payment Card Industry Data Security Standard                                                                                                      |
| [SOC 2](https://us.aicpa.org/interestareas/frc/assuranceadvisoryservices/aicpasoc2report) - System and Organization Controls Type 2: Trust Services Criteria                                              |

# Navigation

Click _Compliance_in the Left navigation menu and select _Standards _option to land in _Compliance Controls_ screen.

The tabs at the top represent the scope of the standards. There are 2 tabs – _Marketplace_and _My Standards_.

## Marketplace

The platform provides a wide range of Pre-defined standards which can help in achieving Compliance and Security standards. These are Pre-loaded for all subscriptions and can be executed on-demand or scheduled.

These standards are available across all tenants and are created by the Product Administrator. It is managed by the platform. In on-premises installations, it will be managed by the on-site administrator.

## My Standards

These standards can be created by end users. These standards would be visible only for users within the tenant. You can add more standards or edit/delete existing standards in this tab based on your role and access policies.

# Compliance Schedules

Schedules can now be set for available compliance standards in the platform. Based on the frequency, time, date, and other specifications provided by users, the compliance standards can be scheduled to run. Running the compliance standards as per their schedules helps in the execution of assessments.

## Viewing Schedules

Perform the following steps to view schedules for compliance standards:

1. Access the platform and go to **Compliance > Standards**.

<Image border={false} src="https://files.readme.io/46eae9e-a1.png" />

2. Go to the **Schedules** tab.

<Image align="center" border={true} src="https://files.readme.io/736b8eb-a2.png" className="border" />

You can view the list of available schedules along with details like the schedule name, compliance standard, cloud account details, recurrence, and date/time when the next schedule will be run.

The **Schedule Details** section on the right of the screen shows the schedule details like next run time, schedule name, compliance standard, recurrence, created time, and last updated.

<Image align="center" border={true} src="https://files.readme.io/78b0016-a3.png" className="border" />

You can see **Upcoming** and **Past** tabs on the top-right side of the screen. The **Upcoming** tab lists the schedules that will be run in future and the **Past** tab lists the schedules that have already run.

<Image align="center" border={true} src="https://files.readme.io/d06a712-b1.png" className="border" />

> 📘 Note:
>
> You can filter the schedules by compliance standards, cloud accounts, and recurrence to view more specific details. To apply a filter, click the **Filter** icon right above the **Schedule Details** section. In the **Filter** pane, select values in the following fields and then click **Apply Filter**.
>
> * In the **Compliance Standards** list, click to select one compliance standard and click **Apply**.
> * In the **Cloud Accounts** list, click to select one cloud account and click **Apply**.
> * In the **Recurrence** list, click to select the frequency of the schedule and click **Apply**.
>
> You can click **Reset** on the **Filter** pane to clear the values added by you for the filter.

## Updating a Schedule

Perform the following steps to update a schedule:

1. On the **Schedules** tab, select a schedule and on the left pane and on the right pane (in **Schedule Details** section), click **Edit**.  
   ![](https://files.readme.io/8153274-a4.png)
2. On the **SCHEDULE** screen, update the required fields, and click **UPDATE**.  
   ![](https://files.readme.io/961e479-a5.png)

A confirmation shows up after the details are updated.

> 📘 Note:
>
> You can filter the schedules by compliance standards, cloud accounts, and recurrence to view more specific details. To apply a filter, click the **Filter** icon right above the **Schedule Details** section. In the **Filter** pane, select values in the following fields and then click **Apply Filter**.
>
> * In the **Compliance Standards** list, click to select one compliance standard and click **Apply**.
> * In the **Cloud Accounts** list, click to select one cloud account and click **Apply**.
> * In the **Recurrence** list, click to select the frequency of the schedule and click **Apply**.
>
> You can click **Reset** on the **Filter** pane to clear the values added by you for the filter.

## Adding a Schedule

Perform the following steps to add a new schedule:

1. On the **Schedules** tab, click the **plus** (**+**) icon.

<Image border={false} src="https://files.readme.io/02dae9f-a9.png" />

2. On the **SCHEDULE** screen, perform the following and click **CREATE**.

* In the **Standard** list, click to select a compliance standard, and click **Apply**.
* In the **Name** box, type the name of the schedule.
* In the **Description** text box, type a description for the schedule. This is not a mandatory field to be filled.
* In the _Schedule Settings_ section, select one option from: **Once, Daily, Weekly, Monthly,** and **Annually**.

<Image border={false} src="https://files.readme.io/c3cd70c-a10.png" />

> 📘 Note:
>
> In the **Schedule Settings** section, based on the selected scheduling option, different fields appear.
>
> * If you select **Once**: Fill the **Set Date** and **Set Time** fields.
> * If you select **Daily**: Fill the **Repeat Every** and **Set Time**fields.
> * If you select **Weekly**: Fill the **Repeat Every, Select Week day(s),** and **Set Time** fields.
> * If you select **Monthly**: Fill **Repeat Every** and one of the following:
>   * **of Every** and **Day** fields
>   * **Select the Day(s)** field
>   * **Last Day of the Month** and **Set Time** fields
> * If you select **Annually**: Fill **Repeat Every, At What Month**, and one of the following fields:
>   * **of Every** and **Day** fields
>   * **Or Select Date of the Month** and **Set Time** fields

> 📘 Note:
>
> You can filter the schedules by compliance standards, cloud accounts, and recurrence to view more specific details. To apply a filter, click the **Filter** icon right above the **Schedule Details** section. In the **Filter** pane, select values in the following fields and then click **Apply Filter**.
>
> * In the **Compliance Standards** list, click to select one compliance standard and click **Apply**.
> * In the **Cloud Accounts** list, click to select one cloud account and click **Apply**.
> * In the **Recurrence** list, click to select the frequency of the schedule and click **Apply**.
>
> You can click **Reset** on the **Filter** pane to clear the values added by you for the filter.

## Deleting a Schedule

Perform the following steps to delete a schedule:

1. On the **Schedules** tab, select a schedule and on the left pane and on the right pane (in **Schedule Details** section), click **Delete**.

<Image border={false} src="https://files.readme.io/3245ad2-a6.png" />

A dialog box displays asking if you would like to delete the schedule or not.

2. Click **OK** to delete the existing schedule.

<Image border={false} src="https://files.readme.io/435d3c3-a7.png" />

<br />

> 📘 Note:
>
> You can filter the schedules by compliance standards, cloud accounts, and recurrence to view more specific details. To apply a filter, click the **Filter** icon right above the **Schedule Details** section. In the **Filter** pane, select values in the following fields and then click **Apply Filter**.
>
> * In the **Compliance Standards** list, click to select one compliance standard and click **Apply**.
> * In the **Cloud Accounts** list, click to select one cloud account and click **Apply**.
> * In the **Recurrence** list, click to select the frequency of the schedule and click **Apply**.
>
> You can click **Reset** on the **Filter** pane to clear the values added by you for the filter.

<br />

# Compliance Notifications

Users can configure notifications for compliance standards. After a compliance standard executes successfully, a notification will be triggered (only if any violations are found) for the configured email/webhook with details about the summary of the execution that will include the violation details.

Perform the following steps to configure notifications:

1. Click **Compliance > Standards > Notifications**.
2. Click **Create New** (**plus** icon) on the top-right corner of the screen.

   <Image align="center" border={true} src="https://files.readme.io/43c3a06-b2.png" className="border" />

   The **Create New Notification** dialog box appears.
3. In the **Please Select Cloud Account** list, click to select a cloud account, and then click **Apply**.
4. In the **Email Address** box, type the email address of the recipient.
5. In the **Webhook** box, type the webhook link.
6. In the **Microsoft Teams Webhook** box, type the Microsoft Teams webhook link.\ <br />
   > 📘 Note:
   >
   > To configure a notification, it’s mandatory to fill at least one field among **Email Address, Webhook**, and **Microsoft Teams Webhook**.
7. Click **CREATE**.

   <Image align="center" border={true} src="https://files.readme.io/ee55944-b3.png" className="border" />

A new notification will now be added for a cloud account. You can view this notification on the left pane of the screen. You can also update or delete notification configurations.

## Update Notification Configuration

To edit/update notification details for an existing notification, perform the following steps:

1. On the left pane, select a cloud account. You can now view the corresponding details in the **Notification Details** section.
2. To update notification details, click **Edit**.

   <Image align="center" border={false} src="https://files.readme.io/5ba9606-b4.png" />
3. You can make the required changes and then click **Save**.

   <Image align="center" border={true} src="https://files.readme.io/d3eb6fe-b5.png" className="border" />

> 📘 Note:
>
> You can click **Delete** to delete the notification configuration.

# Search and Filter Standards

The platform offers search and filter functions to help quickly look for the standards you need. The **Search** bar is available just above the standards list and works based on the Name mapped to it. To filter by Standards, you can click on the **Filter** icon placed to the right end above the standards list. Filtering by Services and Scope is also available.

# Creating My Standards

The platform also provides the option for users to create their own standards and control, which help them to assess their standards. The following steps need to be performed in the _My Standards_ tab of the _Compliance Controls_ screen to create a new standard.

1. Click **New Standard** button.
2. Provide the following details to create the standard.

| **Field**           | **Description**                                                                                                                          |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Name**            | Specify a name for the new compliance standard.                                                                                          |
| **Description**     | Provide a detailed description about the compliance standard.                                                                            |
| **Service**         | Select a required cloud service provider from the dropdown list in which the new compliance standard will be applicable.                 |
| **Scope**           | Select the required boundary to define the area of influence for the compliance standard: Account or Tenant.                             |
| **Compliance Logo** | Click **Choose Logo** button and upload a logo for the new compliance standard.                                                          |
| **Upload JSON**     | Upload a JSON file that has the control attributes defined in it. You can download a sample JSON format that is available for reference. |

3. Click the **Create** button to create the new standard.

A new compliance standard will be created and listed in the _My Standards_ tab.

> 📘 Note:
>
> If any control attribute needs to be added or deleted after the controls are loaded, then controls should be deleted along with created standard before a new control attribute is added.

# Managing Existing Standards

You can manage the existing compliance standards in _My Standards_ tab by using the below explained options.

* By clicking on the _Edit _icon available in the standard, you can update the details configured in the standard.
* By clicking on the _Delete _icon available in the standard, you can delete the standard.

# Working with Standards

You can perform the following operations in compliance standards.

* By clicking on the _Status _icon available in the standard, you can view the status of assessments performed using the standard.
* By clicking on the _Assess _icon available in the standard, you can perform assessment of resources using the standard.
* By clicking on the _History _icon available in the standard, you can view the history of assessments performed using the standard.
* By clicking on the _Controls _button available in the standard, you can view the control objectives associated with the standard.

# Compliance Controls

Compliance controls are individual rules which are enforced by the organization. Each control can be created as required by individual auditing specification and needs. By default, the platform provides few essential controls for each standard, these are essential controls which are required for any organization looking into getting a certification for the standard. Any additional controls can be created as need for a required scenario.

> 📘 Note:
>
> To create a compliance control, the user must have suitable role such as _account_admin_ or _ops_admin_.

## Creating Control Objectives

The following steps need to be performed to create and add control objectives to a compliance standard.

1. Click **Controls** button available in the required standard.
2. Click **Add Control Objectives** button.
3. Specify the required values in the fields.
4. Click **Save Control** button.

A new control will be created and listed in the _Compliance Controls_ tab.

If the control created is automated type, suitable policies can be mapped to the controls from platform polices. The New tenant created is only available in the tenant level, any custom policy created for the control should be available to the current tenant.

## Managing Control Objectives

You can manage the existing control objectives by using the below explained options.

* Controls created by the user can be edited and changed as needed. To edit a control, select the control, navigate to the preview side bar from the menu, select the "_more details_ button" in the preview tab and press the _menu_button ":`" . Select _Edit Control_ option from the menu. After making the changes, click on _Save Control_ button to update the changes.
* To delete a control, select the control, navigate to the preview side bar from the menu, and select _Delete_option from the menu. A pop up will appear asking you to confirm if you want to proceed to delete the control. Click "_OK_" to proceed.

# Updating Manual Type Controls

The controls which cannot be automated are classified as _manual_ type controls. The platform allows the end users to manually update the status of manual type controls.

1. Click **Action** button of the manual type control.
2. Update the _Remarks _field and the updated date.
3. Click **Resolve** to mark it as success or click **Mark Violations** to mark it as violations.
