---
title: Monitoring and Alerts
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
  uri: CloudOps
---
---
title: "Monitoring and Alerts"
slug: "monitoring-and-alerts-1"
hidden: false
createdAt: "2022-10-19T04:48:53.862Z"
updatedAt: "2022-11-15T08:07:46.258Z"
---

## Introduction

Monitoring your cloud resources is critical to ensuring the availability of your resources and positioning yourself to take proactive action before failure scenarios occur. The platform helps in automatically configuring monitoring metrics in your cloud native monitoring mechanisms (e.g. Amazon CloudWatch, Azure Monitor) for all your resources. What's more, you will also get alerts from the platform when the set thresholds are exceeded.

This user guide covers the configurations associated with managing monitoring and alert rules for cloud resources.

The platform helps with automated configuration of alerts in your native cloud monitoring solution, and sends alerts in scenarios where set threshold limits are exceeded for the associated cloud account.

Let’s use CPU Utilization as an example. You can set an alert stating that CPU Utilization above a threshold limit of 90% should be flagged. This alert will be sent as an email to the configured mail addresses.

You can create alert rules for one or more specific resource activities with preferred threshold limits.

## Navigation

Click on **Operations** in the left navigation menu and select **Monitoring & Alerts** to view the **Monitoring Services – Alert Rules** screen.

## Creating a New Monitoring Template

1. To create a new monitoring template, click **Create**.

<Image align="center" className="border" border={true} src="https://files.readme.io/396acf0-Picture_1.png" />

The **CREATE TEMPLATE** dialog box will display now.

2. The following information needs to be entered to create a new monitoring template.

| **Field**               | **Description**                                                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Name**                | Type the template name.                                                                                                                 |
| **Engine Type**         | Select the type of engine for the template.                                                                                             |
| **Type**                | Select the relevant option.                                                                                                             |
| **Service**             | Select the type of cloud provider.                                                                                                      |
| **Resource Type**       | Select the types of resources.                                                                                                          |
| **Classification**      | Select the options for template classification.                                                                                         |
| **Sub Classifications** | Select the sub-classification.                                                                                                          |
| **Scope**               | Select the scope for the template.  For AWS, the option **Region**, and for Azure, the option **Resource Group** have been newly added. |
| **Template Content**    | Select either File or URL.                                                                                                              |

<Image align="center" className="border" border={true} src="https://files.readme.io/41e17e2-b1.png" />

3. When checked, the **Mark as Default** option will consider the newly created template as the default template, and it will be applied whenever a new cloud account is onboarded.
4. Click **Create and Configure** to create the template and go to the next page to configure the alerts.

   <Image align="center" className="border" width="400px" border={true} src="https://files.readme.io/3f4700c-a2.png" />
5. Alerts can be configured for different categories as shown in the below image.

   <Image align="center" className="border" border={true} src="https://files.readme.io/503dfb9-Picture_5.png" />
6. The required alert can be enabled and configured by switching the toggle switch.

   <Image align="center" className="border" border={true} src="https://files.readme.io/8627069-Picture_6.png" />
7. After the required alerts are enabled and configured, click **SAVE ALL** to save the alerts in the template that is created.

## Cloning a Monitoring Template

An existing template can be cloned and edited to create a new template with a customized configuration.

To clone a template, the following steps need to be followed:

1. In the **Actions** column for a listed template, click on the “View” option and then click on the “Clone” option.

   <Image align="center" className="border" border={true} src="https://files.readme.io/ac4dbb0-Picture_7.png" />

2. Enter the name of the cloned template and update the scope, select the “Tag Constraint”, and ”Mark as Default Template” if required.

<Image align="center" className="border" width="400px" border={true} src="https://files.readme.io/1c29052-Screenshot_2022-11-15_at_11.00.02_AM.png" />

> 📘
>
> **Note**: Detailed explanations of “ Tag Constraint” and “ Mark as Default Template” can be found in the “Creating a Monitoring Template” section.

3. Click on “ Clone” to create the new cloned template.

   <Image align="center" className="border" width="400px" border={true} src="https://files.readme.io/859f07c-Picture_9.png" />

<br />

4. Click on “Clone and Configure” to create the clone template and then configure the custom alert configurations.

<Image align="center" className="border" width="400px" border={true} src="https://files.readme.io/7b2cb1d-Screenshot_2022-11-15_at_11.18.55_AM.png" />

5. Enable and configure the alerts by moving the toggle switch.

   <Image align="center" className="border" border={true} src="https://files.readme.io/8dc1f54-Picture_10.png" />
6. After the alerts are enabled and configured, click on the “Save All” option to save the alert configuration.

   <Image align="center" className="border" border={true} src="https://files.readme.io/d3e6ec2-Picture_12.png" />

## Applying Monitoring Template to Cloud Accounts

Existing monitoring templates can be assigned to cloud accounts. In order to do this, the following steps need to be followed:

1. On the Monitoring & Alerts page, click on the “Cloud Accounts” tab as shown below.

   <Image align="center" className="border" border={true} src="https://files.readme.io/dd4bd38-Picture_13.png" />
2. Select “ Apply monitoring template”.

   <Image align="center" className="border" border={true} src="https://files.readme.io/37877b1-Picture_14.png" />
3. After clicking “Apply Monitoring Template,” the below screen will be displayed and the necessary information will need to be entered.

<Image align="center" className="border" width="400px" border={true} src="https://files.readme.io/87fdf17-Picture_15.png" />

| **Field**                      | **Description**                                                                 |
| :----------------------------- | :------------------------------------------------------------------------------ |
| **Select a Cloud**             | Select the required cloud provider from the drop-down list.                     |
| **Select a Cloud account**     | Select the cloud account to which the template needs to be added.               |
| **Choose Monitoring template** | Select the monitoring template which needs to be assigned to the cloud account. |

4. After the required information is entered, click on “Yes, Apply” and the monitoring template will be added to the cloud account.

## Viewing Monitoring Alerts

You can view the monitoring alerts in the following places:

1. By receiving **email alerts** when the specified thresholds are exceeded.
2. By receiving **alerts in other applications** configured using the webhook option.
3. The **Operations Posture Dashboard** lists the monitoring alerts that were activated and unresolved within the last 24 hours. You can view these at the Tenant or Cloud Account level and drill down further to view more details.
4. The **Reports** option in the Left navigation menu has the following reports in the **Monitoring Analytics** section. These reports provide a view of all monitoring alerts that happened in your cloud accounts for any selected time period. You can further slice and dice the data presented in these analytics reports and export as CSV file if required.
   1. AWS Monitoring Alerts
   2. Azure Monitoring Alerts
   3. Multi-Cloud Monitoring Alerts

## Alarm Suppression and ITSM Suppression

In the platform, users can set up alarms for different scenarios. Users also have the functionality to suppress alarms for incidents.

Every alarm set up in the platform triggers alerts, and those alert instances are logged in an ITSM tool. All incidents are sent to users as notifications through emails and ITSM tickets integrated with the platform, so users can take further actions to resolve any issues. For instances where alarms need to be suppressed, users can select a particular alarm or select a group of alarms and suppress them.

Suppressing the alarm will suppress alerts and will also suppress the creation of incident tickets in the ITSM tool. An alarm that is suppressed can be activated later.

Perform the following steps to suppress alarms:

1. Login to the platform and go to **Resources > Inventory**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/2a63cf1-a2.png" />
2. In the **Cloud Services** list, click to select **AWS** and click **Apply**, if not selected already. 
3. In the **Category** list, click to select **Governance**, and click **Apply**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/29897bc-a1.png" />
4. On the left pane, click to select **Alarm Configurations**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/e9a9255-a3.png" />
5. Click the **bell** symbol and then click **Disable(50)**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/3b65584-a4.png" />

The ***Disable Alarm configurations*** dialog box appears.

6. Fill the following fields in the dialog box and click **Disable**.
   * In the **Region** list, click to select a region and click **Apply**.
   * In the **Alarm Configurations** list, click to select the alarms that need to be suppressed and click **Apply**. You can choose the **Select All** option from the list to suppress all alarms in the list.

<Image align="center" className="border" width="300px" border={true} src="https://files.readme.io/01216ba-a5.png" />

This configuration suppresses the selected alarms. **Note that only 100 alarms can be suppressed at a time.**

7. Click the arrow at the bottom-right corner of the screen to navigate to the next page and view the next 50 alarms.
8. Follow the above steps to suppress all relevant alarms.

Users can also click an alarm and in the **ACTIONS** list, select **Disable Alarm** Actions to disable or suppress the selected alarm.

<Image align="center" className="border" border={true} src="https://files.readme.io/5a7409d-a6.png" />

> 📘 Note:
>
> It will take approximately 30 minutes for alarm configuration changes to synchronize and be reflected in the system.
