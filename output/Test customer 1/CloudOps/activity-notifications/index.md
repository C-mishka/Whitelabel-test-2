---
title: Activity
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
Observability is an important aspect of Cloud Governance. You need to be aware of all activities happening in your cloud accounts to be able to control unnecessary activities and take necessary actions on time.

This section handles the configurations associated with managing notifications for cloud management activities happening in your cloud account(s). You can create notification rules for one or more specific activities and define the required notification mechanism – an email, standard webhook, or Microsoft Teams webhook.

## Navigation

Click on Operations in the Left navigation menu and select the Activity option to go to the Activity and Notifications screen.

## Creating a New Activity Notification

The following steps need to be performed to create a new activity notification:

![440](https://files.readme.io/a0596d0-01-Operations-Activity-Creating-New-Activity-Notification-01.png "01-Operations-Activity-Creating-New-Activity-Notification-01.png")

1. Click on the "New" button.
2. Select the Scope involved in the notification: *Account, Tenant*, or *Cloud Account*.
   1. **Account:** Rule will apply to all cloud accounts across all your Tenants in Test Customer 1
   2. **Tenant:** Rule will apply to all cloud accounts added within this Tenant
   3. **Cloud Account:** Rule will apply only to the selected cloud account

> 📘 Note:
>
> If you select "*Cloud Account*" as the Scope, the required cloud accounts must be selected from the Cloud Accounts drop-down list.

3. Select the type of resource in the Resource Type field for which the notification must be enabled.
4. A list of resources will be populated in the Resource field based on the resource type selected. Select the required resource from the list.
5. Select the activities for which notifications should be sent in the Operation field. The activity list is populated based on the resource selected.
6. Tick the Enable by default checkbox to make the notification active as soon as it is created.
7. Click on the Save Configuration button to create the activity notification.

A new activity notification will be created and listed in the Activity and Notification screen.

You can configure the mechanism for the newly created activity notification for email and/or webhook notifications.

1. To select a notification mechanism, select the notification from the list.
2. Specify the email addresses in the Notifications section.
3. Specify the webhook URL in the Webhooks section.
4. Specify the URL retrieved from Microsoft Teams in the Microsoft Teams Webhooks section. 

> 📘 Note:
>
> Retrieve the webhook URL of the required Microsoft Teams channel to configure Microsoft Teams Webhook notifications.

5. Click on the Save button to save any changes.

The activity notification will be configured with the specified notification mechanism. Similarly, you can select the activity notification from the list and modify the notification mechanism whenever required.

## Managing Existing Activity Notifications

You can manage the activity notifications by using the below options:

* Select the required Resource Type and Resources in the drop-down menus to filter and view the activity notifications in the list.
* The activity notification can be enabled or disabled by toggling the On/Off button in the Status column of the list.
* Selecting one or more activity notifications from the list will enable the Bulk Actions option which allows you to either enable or disable the selected activities.
* Select the hamburger button (three horizontal bars) and enable or disable the columns to display or hide them for viewing in the table.

## Viewing Activities

You can view the activities in the following places:

1. Receive email alerts when the selected activities happen
2. Receive alerts on other applications configured using the webhook option under notification
3. The Operations Posture Dashboard lists activities that happened within the last 24 hours. You can view these at the Tenant or Cloud Account level and drill down further to view more details
4. The Reports option in the left navigation menu has the following reports in the Activity Analytics section. These reports provide a view of all activities that happened in your cloud accounts, irrespective of the activity notifications configured. You can further slice and dice the data presented in these analytics reports and export as a .CSV file if required.
   1. AWS Activity
   2. Azure Activity
   3. Multi-Cloud Activity

## Modify Notification Settings

You can change notification settings, such as those for email and webhooks.

1. Click **Governance,** then **Account Governance**.

![1868](https://files.readme.io/e934682-a1.PNG "a1.PNG")

2. Click  **View,** then **View Settings**.

![1873](https://files.readme.io/8f64c2e-a2.PNG "a2.PNG")

3. Click **Governance Configuration,** then **Operations**.

![1219](https://files.readme.io/1b26eb1-a3.PNG "a3.PNG")

4. Click **Modify**. You can add or delete an email address. Additionally, you can add multiple emails.

![1614](https://files.readme.io/022603e-a4.png "a4.png")

5. Click **Finish**.
