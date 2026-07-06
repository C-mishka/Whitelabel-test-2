---
title: Simple Setup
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
  uri: Getting Started
---
**Given below are the steps involved** in setting up the platform for assessment and observability of your multi-cloud infrastructure. 

* Set-up platform account
* Pre-Onboarding (Prepare your Cloud Accounts)
* Onboarding (Add your Cloud Accounts to the platform)
* Post-Onboarding (Validate your Cloud Accounts & Configurations)
* Visibility – View Dashboards on account governance Posture
* Assessment – Get your Governance Assessment Score!
* Insights – Get more insights thru Analytical Reports

> 📘 Note:
>
> The quick start guide focuses on **Assessment Only** use cases. For complete Governance setup, please refer the topics mentioned in the [Advanced Configuration](docs:advanced-setup-for-complete-governance) user guide.

## Setting up Platform Account

You will have your Platform Account created by the designated Sales Engineer (SE) or Customer Success Manager (CSM) that is assigned for your account. If this is not yet created, please get in touch with them or you can write to [support@corestack.io](mailto:support@corestack.io). Once you have your account created, you will be able to login to the platform and get started.

## Pre-Onboarding (Prepare your Cloud Accounts)

There are certain pre-requisites required in your cloud accounts before they can be onboarded into the platform. In a nutshell, it is regarding setting up the right access permissions to your cloud accounts.  

For AWS Accounts, you will have to create an IAM Role for Test Customer 1 with necessary access permissions based on your preference for Assessment-Only or Assessment + Governance to be performed for that account. The platform provides ready-made templates that can be used for this purpose which have appropriate access permissions built-in as part of the templates. 

For Azure Subscriptions, you will have to create an App Registration for Test Customer 1 and then provide an appropriate role assignment for that App based on your preference for Read-Only orRead-Write to be performed for that subscription. 

For GCP Projects, you will have to create either a user account or service account for the platform and then provide appropriate roles for the user account or service account based on your preference for Read-Only or Read-Write to be performed for that project. 

## Onboarding (Add your Cloud Accounts)

It only takes 5 mins to on-board your cloud account into the platform, provided the pre-requisites are taken care of. You can follow the simple guided workflow for the onboarding process for AWS Accounts, Azure Subscriptions, and GCP Projects. Please ensure to keep handy the relevant info such as the IAM Role, App ID, Secret Key etc. when you onboard the accounts. 

From the Account Governance Dashboard, click on “**Add New**” and get started. 

## Post-Onboarding (Validate your Cloud Accounts & Configurations)

Once you have completed adding your cloud accounts into Test Customer 1, you can see them listed as part of the Account Summary Dashboard. As a next step, you can validate if the account has been set-up correctly for all the Products subscribed.

From the Account Governance Dashboard, select the cloud account and click on “View Settings” to see if all the access permissions are available and if there are any errors. 

## Visibility – Dashboards on OSCAR Posture

Test Customer 1 provides the Cloud Governance Posture for each of Products such as CloudOps , FinOps and SecOps. You can review the posture by visiting the respective dashboards of Operations, Security, Cost, Access and Resource. The Account Governance Dashboard provides a consolidated view of all your accounts and also the posture and assessment score for them. 

> 📘 Note:
>
> It may take up to 6 hours from the time you onboarded the account to have the data fully reflected on the dashboards.

## Insights – Get more insights through Analytical Reports

Test Customer 1 also provides insights into your cloud accounts through various analytics reports. Choose from multiple reports available under the respective governance pillars. 

> 📘 Note:
>
> It may take up to 12 hours from the time you onboarded the account to have data reflected in reports.
