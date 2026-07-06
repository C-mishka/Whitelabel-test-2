---
title: AWS Security Hub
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
**AWS Security Hub** is a tool available in the AWS cloud platform. Integrating AWS Security Hub with Test Customer 1 helps users to view all security details in Test Customer 1. In other words, this integration helps users see all security-related findings for their AWS cloud accounts in one place. With this integration, they don’t have to refer to different sources to learn about security findings across their accounts.

AWS Security Hub aggregates all the security findings from AWS, then all those details are made available in Test Customer 1. Users can only view the details. No remediation steps can be taken from Test Customer 1. If a *Security Hub master account* is integrated with Test Customer 1, then accounts that are not onboarded in Test Customer 1 are also displayed in the findings. To view the relevant list of onboarded accounts that are integrated with AWS Security Hub, users must use the available filter options to filter out any irrelevant accounts. If a *Security Hub account* is not the account master and is integrated with Test Customer 1, then accounts that are onboarded in Test Customer 1 will be displayed in the findings.

The cloud account details from AWS are synced at particular periods, and any updated details will be shown in the findings list within Test Customer 1.

## Configuring AWS Security  Hub

Perform the following steps to enable AWS Security Hub settings in Test Customer 1:

1. Access the Test Customer 1 application.
2. On the left navigation pane, click **Governance > Account Governance.**
3. For an AWS account, click **VIEW > View Settings**.

<Image align="center" className="border" border={true} src="https://files.readme.io/ce76feb-b2.png" />

4. Click **Additional Account Settings > Security Tools Integration** tab.
5. Select the **Integrate with AWS Security Hub** checkbox and click **SAVE**.

<Image align="center" className="border" border={true} src="https://files.readme.io/12d6d1c-b1.png" />

A confirmation message is displayed.

## View Security Findings

After the AWS Security Hub integration setting is enabled, you can view the security findings from within the Test Customer 1 application.

Perform the following steps to view security findings:

1. Click **Tools Integrations > Security > AWS Security Hub.**

<Image align="center" className="border" border={true} src="https://files.readme.io/7ecaf35-a2.png" />

The next screen shows the findings related to your AWS cloud accounts. You can view severity, workflow status, region, cloud account name, whether the cloud account was onboarded or not, AWS account ID, compliance status, etc. 

2. Click on a **title** corresponding to a row to view the finding ID, severity, recommendations, workflow status, AWS account ID, created date, updated date, company name, product name, etc. You can expand the sections at the end of the screen to view additional details.

<Image align="center" className="border" border={true} src="https://files.readme.io/1227e26-a1.png" />

3. Click the **square download** icon on the top-right corner of the screen to download the findings.

The security findings can be downloaded in .CSV format, and a maximum of 50,000 records can be downloaded at once. 

> 📘 Note:
>
> * You can select the columns you want to view in the findings list and can readjust the columns.
> * You can also use the **Add Filter** option and apply additional filters like **Cloud Account, Severity, Product Name, Region,** and **Resource ARN**, to refine the findings.

## Notification for AWS Security Hub

The **Notifications** section of AWS Security Hub can be configured to send summary emails to configured users or trigger webhook(s)/Teams webhook(s). The **Notifications** section appears only if permission to integrate with Security Hub is validated successfully and saved. For accounts that are not integrated with Security Hub, this notification configuration cannot be done. 

The notification summary sent to users provides information about the total new findings in Security Hub for the specified cloud account. It includes the split of different products by severity (critical/high/medium/low). It also informs users about the number of findings that were archived since the last sync date. These notification emails are sent every 24 hours after the data sync with the source is completed. 

<Image align="center" className="border" border={true} src="https://files.readme.io/6a3c3bb-a1.png" />

### Configuring Notifications

Perform the following steps to configure emails for notification: 

1. Navigate to the **Account Governance** dashboard and browse to your desired AWS cloud account, then select **VIEW > VIEW SETTINGS**. The Cloud Account Details page should appear. 
2. On the Cloud Account Details page, select **Additional Account Settings** from the left menu then select the **Security Tools Integration** tab. 
3. Click **CONFIGURE**. The **NOTIFICATION SETTINGS** section appears.\
   ![](https://files.readme.io/0917138-a2.png)
4. In the **Email Address** box, type the email address of the recipient. You can enter up to 50 email IDs in this field. 
5. In the **Webhook** box, type the relevant webhook. You can enter up to 20 webhook links in this field. 
6. In the **Microsoft Teams Webhook** box, type the Microsoft Teams webhook. You can enter up to 20 webhook links in this field. 
7. Click to select **Exclude My Email Address** checkbox if you do not wish to receive the notification email. 
8. Click **Save & Apply**.\
   ![](https://files.readme.io/4095f4b-b1.png)

The saved details are displayed in the **Notifications** section as shown below. 

<Image align="center" className="border" border={true} src="https://files.readme.io/276334a-b2.png" />

9. Click **EDIT** to update any existing details and click **DELETE** to delete the notification configuration.

### Roles

Users with the following out-of-the-box roles can configure or edit Security Hub notifications from the **Account Governance** screen:

* Account Admin
* Compliance Admin
* Security Admin
* Partner Service Admin
* Tenant Admin
* Provider Admin
* Delegation Admin
* Workload Owner
