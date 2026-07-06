---
title: Budget Creation (Cost Metrics) (old)
excerpt: >-
  The budget creation feature in the platform empowers organizations to
  streamline their financial planning and control their spend.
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

By providing a structured approach to budget management, this feature helps users maintain visibility over expenditures, ensuring alignment with business goals, and efficient resource allocation.

Users can create **budgets** using different cost metrics — **Billed Cost, True Cost (Contracted Cost), and Amortized/Effective Cost.** Visibility of cost metrics in budgets is governed by RBAC permissions, ensuring that users can manage budgets with authorized metrics. All budget rules and calculations are based on the selected cost metric. The Budget detail views displays the chosen cost metric used for calculations. 

![Introduction](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2Fa1WD6NMSQZADCowGtUuooX_doc.png?alt=media\&token=2c2e21ae-6610-4ae2-8f36-6a33cfc85477)

# Create Budget

### 1\. Login to the Platform

You should see a landing page based on your preferences.

### 2\. Navigate to "FinOps" in the Menu

To access the **Budget** page, on the left navigation pane of the platform, click **FinOps**.

### 3\. Select "Budget" in the Menu

Click **Budget**. The **Budget** page appears and shows the budgetary allocations and forecasts.

![Select 'Budget' in the Menu](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FfRbH135g3ueAE6MjgWrFqi_doc.png?alt=media\&token=8e358033-9f51-45e4-ba34-34aef38b3324)

### 4\. Create a New Budget

To initiate the budget creation workflow for tracking and controlling your financial expenditures, click **Create Budget**.

To add a new budget rule, first add basic details for your budget and set the duration, scope, amounts, and more. After that, setup thresholds and passive actions like email alerts or automated actions. The last step is to review a summary of the budget configurations before saving and creating your budget rule.

![Create a New Budget](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2F5oABv1fzuwvkbDAC7T8VN6_doc.png?alt=media\&token=0b53eb36-05b5-42ef-a3e1-5ca24415f674)

### 5\. Enter "Budget Name"

In the **Budget Name** box, type the name of the budget.

![Enter 'Budget Name'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2Fdh14HhroTjb4KgcdpLykbv_doc.png?alt=media\&token=f5c11331-ff7e-47d0-951d-8b0558fd4906)

### 6\. Select Budget Type from the drop-down

In the **Budget Type** drop-down list, select the **Cost** option to define what financial aspects you will manage within this budget.

### 7\. Select Budget Currency from drop-down

In the **Budget Currency** drop-down list, select a currency.

![Select Budget Currency from drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2F2jrZ2Lf1fJCyxn5bFJv8EP_doc.png?alt=media\&token=6d415750-ddae-4011-a59c-06dd5b3805f6)

### 8\. Select "Budget Reset Period"

In the **Budget Reset** Period drop-down list, select one option from -- **Daily, Monthly, Quarterly**, and **Annually**.

![Select 'Budget Reset Period'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FfQFDb7DhwBNN7Cz6uUxAWj_doc.png?alt=media\&token=010caf26-72c9-4f0e-bd04-1f5776ed8b5a)

### 9\. Select Budget Effective Dates

In the **Budget Effective Dates** field, select either **Recurring Budget** or **One-time Budget**.  

* **Recurring Budget:** This budget will renew on the first day of every monthly billing period.
* **One-time Budget:** This budget won't reset after the budget period, and are tracked until the specified end date.

### 10\. Select "Budget Start Date"

In the **Budget Start Date** field, click the calendar and select a budget start month and year.

### 11\. Select "Budget Expiry Date"

In the **Budget Expiry Date** field, click the calendar and select a budget expiry month and year.

### 12\. Select Budget Scope

In the **Budget Scope** field, select one of the following:

* **Tenant Scope:** Setup and manage this budget at an individual tenant level.
* **Cloud Scope:** Setup and manage this budget for a specific cloud provider under a tenant.
* **Custom Scope:** Setup and manage this budget at one or more cloud account levels.

  Based on the selected option, you will see some fields that appear below and needs to be filled. Eventually, based on the selected options, users will be able to view a graph that appears below.

### 13\. Select "Custom Scope"

If you select the option **Custom Scope**, then fill the following fields:

* **Tenant:** In this drop-down list, select a tenant.
* **Cloud Provider:** In this drop-down list, select applicable cloud providers and then click **Apply**.
* **Cloud Account:** In this drop-down list, select all relevant cloud accounts and then click **Apply**.
* **Cost Metric:** In this drop-down list, select one option from -- **Billed Cost, Effective Cost**, and **Contracted Cost**.

The **Historical & Forecast View** section displays forecast costs and graph as per the selected options.

### 14\. Apply Advanced Filters

**Note:** Advanced filters can be applied only for the **Custom Scope**.

To apply adanced filters, click **Add**. The **Advanced Filters** dialog box appears. In the drop-down list that appears, select an option.

* If you select **Tags**, then the **Tag Key** drop-down appears and you must select a value. After filling tag key, the **Tag Values** drop-down list appears and you must select all applicable values. To add the selected details as filters, click **Add Filters**.
* If you select **Location**, then a drop-down list appears below and you must select all applicable locations. To add the selected details as filters, click **Add Filters**.

  After selecting all filtering options, click **Apply Filters**.

![Apply Advanced Filters](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2F1XjXJBSGyqSFV7R9yXvEC3_doc.png?alt=media\&token=142e38e2-b878-4119-8891-d824dfa4c92b)

### 15\. Select "Tenant Scope"

If you select the **Tenant Scope**, then fill the following fields:

* **Tenant:** In this drop-down list, select a tenant.
* **Cost Metric:** In this drop-down list, select one option from -- **Billed Cost, Effective Cost**, and **Contracted Cost**.

  The **Historical & Forecast View** section displays forecast costs and graph as per the selected options.

### 16\. Select "Cloud Scope"

If you select the **Cloud Scope**, then fill the following fields:

* **Tenant:** In this drop-down list, select a tenant.
* **Cloud Provider:** In this drop-down list, select applicable cloud providers and then click **Apply**.
* **Cost Metric:** In this drop-down list, select one option from -- **Billed Cost, Effective Cost**, and **Contracted Cost**.

  The **Historical & Forecast View** section displays forecast costs and graph as per the selected options.

### 17\. View Historical & Forecast View

View the forecast details and a graph in the **Historical & Forecast View** section. The details that you see in this section is based on the options you have selected for the budget scope.

### 18\. Specify Your Budget Amount

In the Specify your budget amount field, select one option from the following:  

* **Fixed Value for Budget Period:** For this option, set a fixed amount for the budget period.  
* **Monthly Budget Planning:** For this option, set the starting amount and the growth rate for each budget period.
* **Monthly Budget Planning:** For this option, suggestions are provided and users have the option to modify them as per their need.

### 19\. Select "Fixed Value for Budget Period"

If you select the option **Fixed Value for Budget Period**, then in the **Enter Budget Amount** box, enter the budget amount.

### 20\. Select "Monthly Budget Planning"

If you select the option **Monthly Budget Planning**, then enter the budget amount in the **Enter Budget** amount box and in the **Monthly budget growth %** box, enter the budget growth percentage amount.

### 21\. Select "Monthly Budget Planning"

If you selct the option **Monthly Budget Planning** (last option), then month-wise suggested budget amount shows up and the user can modify the amount as per need.

![Select 'Monthly Budget Planning'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2F93aAmaDY9CScT11663k2yi_doc.png?alt=media\&token=55b24dba-55cc-4015-ab42-c1c49d42024d)

### 22\. Save Details on Page

Click **Save & Next** to save the details and go to the next page.

![Save Details on Page](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FsPcQdV7mJgtQFoHNGvVNfF_doc.png?alt=media\&token=be47bf38-2272-4dab-b043-c6d6cc3a5454)

### 23\. Select an Option for Budget Thresholds

On the next page, in the **Budget Thresholds** field, select either **Actual Cost (%)** or **Forecasted Cost (%)**. In the **% of Budgeted Amount** box, enter the budget percentage.

![Select an Option for Budget Thresholds](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FszKp2JdoinCrQXQJqeNztb_doc.png?alt=media\&token=17e6212f-c110-443c-b2ae-99f464abed7e)

### 24\. Add Budget Notification

To add a new notification for the budget, click **\+Notification** .

![Add Budget Notification](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2Ffc7gxxbxvhqyZCXUNjmSGh_doc.png?alt=media\&token=e56a65f7-c047-45fa-acf7-447a174d226f)

### 25\. Create New Notification

To create a new notification, click **Create New**.

### 26\. Enter "Notification Settings Name"

In the **Notification Settings Name** box, enter the name of the notification.

![Enter 'Notification Settings Name'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2Fk1oLHYEqH7Mf9CsNhzqmHy_doc.png?alt=media\&token=8d810500-9117-4aae-8624-0a92a6ffb810)

### 27\. Enter Email Addresses

In the **Email Notifications (Max 15)** text box, enter the email address(es) of recipients.

**Note:** To remove an email from the notification list, in the **Email Notifications (Max 15)** text box, click the cross icon (**X**) to remove an email.

![Enter Email Addresses](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FhgPVM4JMjWgrRC4DokgwGG_doc.png?alt=media\&token=93af3d3d-0b33-4d7e-ae69-8ee8f16633ce)

### 28\. Confirm the Addition of Email Addresses

Click **Add** to confirm the addition of email addresses to your notification list for prompt alerts.

### 29\. Select an Option in "Other Notifications" drop-down

In the **Other Notifications** drop-down list, select **ITSM**. The **ITSM Alerts** drop-down list appears.

### 30\. Select an Option from "ITSM Alerts" drop-down

In the **ITSM Alerts** drop-down list, select **ServiceNow** and then click **Add**.

![Select an Option from 'ITSM Alerts' drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2Fkp9dFdzWY6ikQciUdVGYuj_doc.png?alt=media\&token=d3acb9e4-c1de-4490-8a19-62ae20c685e4)

### 31\. Save Notification Details as Template

To save the details added in the notification as template, click **Save as template**.

**Note:** To remove an ITSM notification, in the **Configured Notifications** section, click the delete icon.

![Save Notification Details as Template](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FdPBHLWipkR9uJRzCGPFsDX_doc.png?alt=media\&token=1932d486-e7c4-4ff9-b3a7-378974ac1941)

### 32\. Add Multiple Notifications

Users can set up multiple notifications. To remove a notification, click **Remove** corresponding to the notification number. You will be able to see messages on the screen upon completion of every action. For example, when a notification is created, you will be able to see a message stating the same.

![Add Multiple Notifications](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FjT79w61W22vnQmjrHYa6xZ_doc.png?alt=media\&token=6aa595b6-7a4c-456e-afea-7ba3676128ad)

### 33\. Add New Budget Action

To create a budget action, click **\+Budget Action > Create New** . You can now see the **Budget Actions** section where relevant details needs to be filled. In the **Budget Action Name** box, enter the name of the budget action.

### 34\. Select Action Type

In the "**Which action type should be applied when the budget threshold has been exceeded?**" drop-down list, choose an action that aligns with your budget management strategy. The available actions are **Stop Instance** and **Terminate Instance**.

### 35\. Confirm if the Action Should be Performed Automatically

In the "**Do you want this action to be performed automatically when this threshold is exceeded?**" field, select either **Yes** or **No**. If you select **No**, then you can manually select the resource and apply the budget action when an alert event for this threshold occurs.

![Confirm if the Action Should be Performed Automatically ](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FkZW6og2nMxZ2VkekPVYXy1_doc.png?alt=media\&token=63dfaa5d-c7b6-42a7-992e-66a08ab48ffa)

### 36\. Add Selected Resources

If you select **Yes**, then you need to add resources.

To add resources:

* Click **Select Resources** to add resources.
* First, select the cloud provider.
* Based on the selected cloud provider, you will get the **Cloud Account** drop-down list where you can select all applicable options and then click **Apply**.
* Click on the relevant tick marks to select the corresponding resource IDs.
* After this, click **Add Selected Resources**. You can view the selected resources on the right panel.

![Add Selected Resources](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FhNBHdSsuYiHVwXgXKwwspt_doc.png?alt=media\&token=82fe91c6-df6f-42fc-b396-94ff06f070b0)

### 37\. Apply the Action

On the right side of the screen, you can view details related to **Potential Cost Avoidance** for the selected resources. Finally, click **Apply** to confirm the action.

![Apply the Action](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2Fv1JJvw8RzZxJ8AMZGJLGCa_doc.png?alt=media\&token=d0f934ac-4301-4c1b-8633-a8b892912333)

### 38\. Select Notification Type for Alert

In the "**How do you want to be alerted when this action is run?**" field, select one of the following options:

* Use existing notifications settings
* Use different notifications settings
* None

![Select Notification Type for Alert](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FvJmCprVJGYKksGM4HnyaFK_doc.png?alt=media\&token=c5fbf661-d896-44ba-a343-4bc47d094e30)

### 39\. Select an Alert Option

* If you select the option **Use existing notifications settings**, then a drop-down list appears below. In this drop-down list select a notification template as per which alerts will be sent.
* If you select, “**Use different notifications settings**”, then fill the following details:

  * In the **Email Notifications (Max 15)** text box, enter the email address(es) of recipients and then click **Add**.
  * In the **Other Notifications** drop-down list, select **ITSM**. The **ITSM Alerts** drop-down list appears.
  * In the **ITSM Alerts** drop-down list, select **ServiceNow** and then click **Add**.
  * To save the details added in the notification as template, click **Save as template**.

    **Note:**
  * To remove an email from the notification list, in the **Email Notifications (Max 15)** text box, click the cross icon (**X**) to remove an email.
  * To remove an ITSM notification, in the **Configured Notifications** section, click the delete icon.
* If you select **None**, then no action is needed.  You can add multiple budget actions.

### 40\. Save Details on the Page

Click **Save & Next** to save the details you have added and go to the next page.

![Save Details on the Page](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FqWCwteV5tZQi1pqx8Xpmin_doc.png?alt=media\&token=0e14821b-e054-4046-8088-6a382e230407)

### 41\. Review Details and Submit Budget Details

The last step in budget creation is to review a summary of the budget configurations before saving and creating your budget rule. You must review all the details in **Basic Budget Details** and **Alerts Thresholds & Actions** sections before proceeding ahead.

Click **Submit Budget** to submit your budget. This completes the budget creation process.

![Review Details and Submit Budget Details](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FtJSeHrT5N6DPQFdNet9AZd%2FxtRLiczc5wTQyFkVoPrBhQ_doc.png?alt=media\&token=e95cb8f7-94f1-44c3-905a-1c1adfa98182)
