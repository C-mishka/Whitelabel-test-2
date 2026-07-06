---
title: Webhooks for Microsoft Teams
excerpt: >-
  Learn how to create a webhook in Test Customer 1 and integrate it with Microsoft
  Teams to send alert notifications to a specified Teams group.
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
# Overview

A **webhook** is a lightweight API that powers one-way data sharing triggered by certain events in a software application. They enable applications to share data and functionality with optimized use of server resources. Whenever an event occurs, a webhook allows the application to push data from the triggering event to another application in order to perform an action — such as sending an email notification/alert to a set of users. 

This document will provide information on how to integrate Test Customer 1 with Microsoft Teams using webhooks.

## Pre-requisites

1. Create a group on Microsoft Teams for receiving alert notifications.
2. Assign members to the group accordingly.

# Configuring the webhook

Login to Microsoft Teams and select the group you just created (to which the alert notifications will be sent).

![](https://files.readme.io/8d9861b-Screenshot_2022-06-20_at_4.30.44_PM.png "Screenshot 2022-06-20 at 4.30.44 PM.png")

Once the group is selected, click the **...** option next to the group name and select the option **"Get link to team."**

![](https://files.readme.io/bfaed10-Screenshot_2022-06-20_at_4.31.20_PM.png "Screenshot 2022-06-20 at 4.31.20 PM.png")

Copy the link displayed in the field.

![](https://files.readme.io/7e66edd-Screenshot_2022-06-20_at_4.31.33_PM.png "Screenshot 2022-06-20 at 4.31.33 PM.png")

Next, login to Test Customer 1 and navigate to **Account Governance.** Then choose the account for which the notification needs to be triggered. Under the **Action** column, select **View** to open the drop-down menu, then select "View Settings."

> 📘 Note:
>
> For this user guide, we will be using an AWS cloud account as an example.

![](https://files.readme.io/8e281d1-Screenshot_2022-06-21_at_3.23.40_PM.png "Screenshot 2022-06-21 at 3.23.40 PM.png")

Once the "View Settings" option is selected, go to the  the "Governance Configuration" tab and select **Alerts** to expand the drop-down tab. You may see a message stating no alerts have been configured for this cloud account yet. 

Click **Configure** to open the alert configurations prompt.

![](https://files.readme.io/f34450d-notif1.png)

In step 1, before you can create a webhook alert, Test Customer 1 needs to validate that all the necessary permissions are working properly. To do this, select the **Create Sample Alert** bubble, wait for all the check marks to turn green, then click **Next.**

![](https://files.readme.io/6086ad8-notif2.png)

In step 2, Test Customer 1 will create the sample alert and run it to validate everything is working properly for the connection between your cloud account and Test Customer 1.

![](https://files.readme.io/69ccfcb-notif3.png)

You may need to scroll down to see the **Validate** and **Next** buttons. You cannot proceed without first clicking the Validate button to validate the process. 

![](https://files.readme.io/37b615c-notif4.png)

If you like, you can choose to check the **Apply Default Template** box (optional) to use the default alert template provided by Test Customer 1. Next, click **Validate**, then wait a moment. You should see a green success message appear above the buttons, and the **Next** button will now be enabled. Click **Next** to proceed.

![](https://files.readme.io/13b7cc9-notif5.png)

In step 3, you should see a few options for where you can choose to send this alert to, including **Email**, **Webhook**, and **Microsoft teams Webhook**.

![](https://files.readme.io/884ec20-notif6.png)

To create a Teams webhook, paste the link copied from Teams previously in the **Microsoft Teams Webhook** box, then click on the **Finish** button. 

You may need to scroll down further to see the **Finish** button.

![](https://files.readme.io/821eb34-Screenshot_2022-06-21_at_3.32.jpeg "Screenshot 2022-06-21 at 3.32.jpeg")

After the configuration is successfully saved, Test Customer 1 will now trigger notifications for any alerts and send them to the specified group in Microsoft Teams.

![](https://files.readme.io/b8c7416-Screenshot_2022-06-21_at_3.31..jpg "Screenshot 2022-06-21 at 3.31..jpg")
