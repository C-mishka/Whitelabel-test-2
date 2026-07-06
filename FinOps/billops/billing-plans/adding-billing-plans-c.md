---
title: Adding Billing Plans (old)
excerpt: >-
  This guide provides more detailed instructions on how to add a new Billing
  Plan in the platform.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: FinOps
---
# Introduction

The new **BillOps** module offers comprehensive billing operations for **multi-cloud and multi-account environments** (AWS, Azure, GCP, OCI). It introduces **Billing Plans** to streamline and scale billing configurations across partners with features like flexible pricing rules, dynamic cost metric targeting (e.g., List Cost, Unblended Cost), and rule execution control.

**Key features include:**

* **Contracted Cost** included as a cost metric
* **Adjustments** like markup, discount, and margin
* **Temporal rule flexibility** (past 37 months up to 3 years ahead)
* **Multi-partner scalability** with rule inheritance and overrides

From setting up plan names to defining pricing rules, this guide will walk you through each step to create new Billing Plans and manage them within the platform.

**Note:** Billing Plans are available via **UI and API**, though charge allocation is **currently API-only**.

![Introduction](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2FwRag4z2UfBShmXS3HNmNDk_doc.png?alt=media\&token=170a3d71-1b27-46bd-a8ae-3906243fa2a4)

# Add Billing Plans

Perform the following steps to add a billing plan:

### 1\. Login to the Platform

You should see a landing page based on your preferences.

### 2\. Navigate to "FinOps" in the Menu

On the left navigation pane, click **FinOps**.

### 3\. Select "BillOps" in the Menu

Navigate to the **BillOps** sub-section, and select it.

### 4\. Select "Billing Plans"

Under BillOps, select **Billing Plans**. The **Billing Configuration** screen appears -- here users can view the existing Billing Plans and their status.

![Select 'Billing Plans'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2F3bRsmEBPh9KA4RJr1ZwK2M_doc.png?alt=media\&token=0602ad88-eaa5-4d22-9f78-ace283b442a8)

### 5\. Adding a New Billing Plan

To add a new Billing Plan from the Billing Configuration page, first select the **Actions** button.

### 6\. Click "Add Billing Plan"

Click **Add Billing Plan** to initiate the process of adding a new Billing Plan.

![Click 'Add Billing Plan'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2Fnsj7M6s5c5qyy1QTeJ92i2_doc.png?alt=media\&token=9e1e30e2-8464-4d57-9d77-8fa7053058fd)

### 7\. Enter "Plan Name"

In the **Plan Name** box, type the name of the Billing Plan.

![Enter 'Plan Name'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2F4znwFtV5qMWrxUxUvQiJ4x_doc.png?alt=media\&token=466d3f80-f219-46fc-b776-286fdfda6779)

### 8\. Fill "Plan Description"

In the **Plan Description** text box, type description about the plan.

### 9\. Select an Option in "Billing Plan Processing Dependency" drop-down

In the **Billing Plan Processing Dependency** drop-down list, click to select an option.

### 10\. Select Notes or Attachments

Click to select either **Notes** or **Attachments**.

![Select Notes or Attachments](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2Fab88JLmPorYKq4k4JLB3NQ_doc.png?alt=media\&token=eafb48cd-e507-437a-81cd-64f175fd3d8c)

### 11\. Add Notes

If you select **Notes**, then you can add notes about the Billing Plan in the text box the appears.

### 12\. Select "Attachments"

If you select **Attachments**, then you can add any relevant attachments about the Billing Plan.

![Select 'Attachments'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2FngdZhGzXhCPKcjP2ooMx7B_doc.png?alt=media\&token=517b9e56-04a8-4696-a99d-1226d58c0e07)

### 13\. Go to Next Page

Click **Next** to proceed to the next step.

### 14\. Select a Scope

In the **Scope** section, select the cloud account scope.

* In the **Tenant** field, click the drop-down list, select the required options, and click **Ok**.
* In the **Cloud Provider** field, click the drop-down list and select the cloud provider.
* In the **Cloud Account** field, click the drop-down list, select the required options, and click **Ok**.

![Select a Scope](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2Fp8BPzHc4zXGUXth9iWX6Ta_doc.png?alt=media\&token=b21f9eb5-e92c-44ab-80ed-83f4f1c40e32)

### 15\. Add Additional Filters

Click **ADD+** to add additional filtering fields to define the account scope.

### 16\. Select "Cloud Account Tag Key Value"

For example, from the available list of options, select **Cloud Account Tag Key Value**.

![Select 'Cloud Account Tag Key Value'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2Fh8aL3r5MVQc5joBfSpiLK4_doc.png?alt=media\&token=f7b6a59e-ef12-4e57-906d-b20a22cef384)

### 17\. Select Value for the Filter

Click the drop-down list for **Cloud Account Tag Key Value** filter, select the relevant values, and then click **Ok**.

### 18\. Select "Plan Start Month"

In the **Plan Start Month** field, click the calendar and select the plan start year and month.

![Select 'Plan Start Month'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2FpxAyUeQ6KT3GohAZJQsRfT_doc.png?alt=media\&token=a99f9144-ccc8-43dd-a768-6236a8324090)

### 19\. Select "Plan End Month"

In the **Plan End Month** field, click the calendar and select the plan end year and month.

### 20\. Select an Option from "Base Cost Metric" drop-down

In the **Base Cost Metric** drop-down list, click to select an option and click **Next**.

The available options for **Base Cost Metric** are **Cost, Attributed Cost**, and **Contracted Cost**.

![Select an Option from 'Base Cost Metric' drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2Fg8xQArgotKnL2CnomKMguQ_doc.png?alt=media\&token=f82e5f06-0295-4204-ba9f-bb4cdebed9a9)

### 21\. Add Pricing Rule

To add a pricing rule, click **Add Pricing Rule**.

### 22\. Select a Pricing Rule Category

In the **Pricing Rule Category** field, select either **Usage Charges** or **Indirect Charges**.

![Select a Pricing Rule Category](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2FhDurzVDhEYT31rrEAP5XfS_doc.png?alt=media\&token=b8adc7a6-fd12-4d24-a5d7-80be9680ea56)

### 23\. Enter Plan Name

In the **Plan Name** box, type the name of the pricing plan.

![Enter Plan Name](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2F223qv7qtzqNXoxSMhgef4b_doc.png?alt=media\&token=60499157-f3b3-4767-9b40-028bfbc21016)

### 24\. Add Pricing Rule Description

In the **Pricing Rule Description** text box, add the rule description.

### 25\. Select Notes or Attachments

Click to select either **Notes** or **Attachments**.

### 26\. Add "Notes"

If you select **Notes**, then you can add any relevant notes about the Billing Plan.

### 27\. Select "Attachments"

If you select **Attachments**, then add any relevant attachments about the Billing Plan.

![Select 'Attachments'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2FwMX3Gb61YahnHemSpzra1d_doc.png?alt=media\&token=e859f176-ce91-4f36-983b-2334c0d48994)

### 28\. Fill Details in "Pricing Rule Scope" Section

In the **Pricing Rule Scope** section, fill the following fields:

* In the **Tenant** field, click the drop-down list, select the relevant options, then click **Ok**.
* In the **Cloud Provider** field, click the drop-down list, and select a cloud provider.
* In the **Cloud Account** field, click the drop-down list, select the relevant options, then click **Ok**.
* In the **Charge Category** field, click the drop-down list, select the relevant options, then click **Ok**.

![Fill Details in 'Pricing Rule Scope' Section](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2Fsy82LXupzgBpma8WhvntQR_doc.png?alt=media\&token=158b1914-9926-4344-b38a-c802140d5481)

### 29\. Add Additional Filter

To add additional filters, click **ADD+** and select an option.

### 30\. Select "Resource Category"

For example, in this case, select the option **Resource Category**.

### 31\. Click drop-down and Select Options for the Filter

Click the drop-down list for the selected filter, select the relevant options, and click **Ok**.

![Click drop-down and Select Options for the Filter](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2F4WgLtwkg94cmfLqa3aPGuX_doc.png?alt=media\&token=5197dc01-600a-413e-b926-b14a5e9862d2)

### 32\. Click "Select All"

You can click **Select All** to select all available options from the drop-down list or click **Clear** to remove all selected options.

### 33\. Enter "Plan Start Month"

In the **Plan Start Month** field, click the calendar icon and select the start year and month.

![Enter 'Plan Start Month'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2F1u5SdCQiM6BKr26WwEBkRR_doc.png?alt=media\&token=714daeef-7221-421b-9226-6ffd899bc7bf)

### 34\. Enter "Plan End Month"

In the **Plan End Month** field, click the calendar icon and select the plan end year and month.

![Enter 'Plan End Month'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2FhnWpawFbAZmayWmc9sgzVC_doc.png?alt=media\&token=63759e48-0e5e-4251-9dd0-8becfd10ef8b)

### 35\. Select Rule Type from drop-down

In the **Rule Type** drop-down list, select one option from -- **Markup, Discount**, and **Margin**.

![Select Rule Type from drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2Fhy8gsu7qyAviAYSrafHpDT_doc.png?alt=media\&token=8a9de6e0-bac3-4b67-b4a7-e564e49b1880)

### 36\. Select Base Measure from drop-down

In the **Base Measure** drop-down list, click to select one of the following options:

* Billed Cost
* Effective Cost
* List Cost
* Contracted Cost

### 37\. Select Rule Logic and Enter Value

In the **Rule Logic** field, select either **Percentage** or **Tiered** and then in the **Value** box, enter the pricing value percentage.

After that, click **Save Pricing Rule** to save the pricing plan. The newly added pricing rule appears as a line item on the **Pricing Rule** page. Finally, after adding the pricing rule, click **Finish** to save the billing rule.

![Select Rule Logic and Enter Value](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1kWzwcJk5q74BBvCS73xqz%2FoLqQrvoW16u6grNR3yzSAy_doc.png?alt=media\&token=56124bf4-400c-4bf9-89f3-7cb8c74c1d28)

The guide covered a comprehensive walkthrough of adding billing plans in the platform, including creating plan names, entering details, specifying scopes, selecting metrics, and setting pricing rules. By following these instructions, users can efficiently set up and manage billing plans in the application.
