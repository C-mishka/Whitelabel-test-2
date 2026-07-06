---
title: Webhook Integration for Policy Schedules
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
# Overview

The integration of webhook with scheduled policy executions through external APIs allows notifications to be sent to configured webhooks along with email recipients. This allows real-time notifications to be sent to configured webhooks as per the policy execution schedule. 

While configuring notifications in the platform, users can see both email recipients and webhooks. To ensure persistence, the notification configuration is stored in the **schedule collection**. 

## Validation & Limits

There is a limit for email recipients and webhooks. A maximum of 10 webhooks and 25 email recipients can be configured per schedule. 

# Policy Scheduling via User Interface

Users can schedule a policy execution in the Test Customer 1 platform by navigating to **Governance > Guardrails > Policies > Execute** (for the policy that needs to be executed) > **Schedule** and **Notifications** section. The policy will be executed as per the details added in **Schedule Settings** section. 

Users can view the policy schedule details by going to the **Schedules** tab. In this tab, they can select the specific policy for which they want to view details. The **Schedule Details** section shows the policy schedule details as per which policy execution happens. 

<Image align="center" className="border" border={true} src="https://files.readme.io/2695bf9014d390278474aefa59ece3e8d2bd8dcd343cef78acecbf4afa0dd2ec-Pic1.png" />

After the successful execution of the policy, email report is generated and sent to the recipients. Refer to the sample email shown below. 

<Image align="center" className="border" border={true} src="https://files.readme.io/049961b1a4e5c3ad52363d8db32afb93be6c391d08cd377b755e646f77d79a28-Pic2.png" />

# Policy Scheduling via Schedule Create API

While scheduling the policy via API, you can see that the **notification\_configuration** attribute includes both **email\_recipients** and **webhooks**. After the schedule is created, notifications will be sent when the policy gets executed. 

> 📘 Note:
>
> Webhook is not currently shown in the user interface.

<Image align="center" className="border" border={true} src="https://files.readme.io/c023b52b3f506dd1ac93ecdbf82adee0fb57e4cd02545a2f28d0426f90865a64-Pic3.png" />

A sample Slack notification is shown below.

<Image align="center" className="border" border={true} src="https://files.readme.io/eac5850adb8fe9edcf90f1ad80cb04742b4d9c31c20def44bd7cc00c5007ad47-Pic4.png" />
