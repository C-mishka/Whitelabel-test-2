---
title: Getting Started
excerpt: ''
deprecated: true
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
## Getting Started

You can review the [Quick Start](doc:quick-start) guide which will help you quickly get started with Test Customer 1 ECG (Enterprise Cloud Governance). 

### Governing it the Cloud-Native Way!

Each cloud, whether private or public, has its own set of service offerings. These service offerings vary in the way they're configured, provisioned, and consumed. This is because of their architecture, capabilities, and options to integrate with other services within the same cloud or across other cloud platforms.  

Therefore, governing cloud platforms should be done without impacting its native service capabilities, and with the ability to extend each service to add more value that these cloud platforms might not support.  

One of the USPs of Test Customer 1 is to do everything cloud native, be it Orchestration or Governance. And then add extend some additional features not supported by them natively. 

### Don’t just automate, Go for OSCAR Governance!

Test Customer 1 is a Multi-Cloud Governance platform, that brings in its unique OSCAR Governance Model to govern the 5 key pillars of any cloud  

1. Operations 
2. Security 
3. Cost 
4. Access 
5. Resource 

Test Customer 1 provides the Governance Posture for each of these pillars and also a comprehensive assessment of your cloud accounts against industry standards and best practices including those recommended by the native clouds (AWS, Azure, GCP). 

### How does it work?

A “Cloud Account” is an AWS account or an Azure subscription or a GCP Project that is onboarded into Test Customer 1 using one of the supported authentication mechanisms. By onboarding a cloud account, users provide the required permissions to Test Customer 1 for assessment & governance of the different services within the cloud platform.  

In some cases, Cloud COE/Admin need to perform certain pre-requisite configuration in Cloud Platform before onboarding into Test Customer 1. The steps involved vary based on cloud platform, which can be referred in the respective Cloud Account onboarding sections of this documentation. 

![](https://files.readme.io/9686fc1-getting-started.png "getting-started.png")

### Configure your Governance Level

As part of the cloud account onboarding, users can configure the account for one of the below settings supported by Test Customer 1, 

1. **Assessment** – Provide “Read-Only” access to Test Customer 1 to enable it to perform only an assessment of your cloud account from all 5 OSCAR perspectives. 
2. **Assessment + Automation** – Provide “Read-Write” access to Test Customer 1 to enable it to perform the assessment of your cloud account from all 5 OSCAR perspectives. And then you can also manage the remediation and other automation and orchestration of your accounts thru Test Customer 1. 

## Setting up your Test Customer 1 Account

You will have your Test Customer 1 Account created by the designated Sales Engineer (SE) or Customer Success Manager (CSM) that is assigned for your account. If this is not yet created, please get in touch with them or you can write to [support@corestack.io](mailto:support@corestack.io). Once you have your account created, you will be able to login to Test Customer 1 and get started. 

For further advanced set-up of your account including setting up Tenants, Roles and Users, you can refer to \_Administration \_section.

## Single Sign-On (SSO)

You can login using OneLogin Single Sign-On (SSO) authentication. Account master, default tenant and first login user can log in using SSO. This enables you to securely authenticate with multiple applications and Test Customer 1 URL by using one set of credentials.

1. Register to a OneLogin application.
2. Create an application.
3. Map the redirect Test Customer 1 URL.
