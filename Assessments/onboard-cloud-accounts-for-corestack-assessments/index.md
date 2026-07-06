---
title: Onboard Cloud Accounts for Assessments
excerpt: Learn how to onboard cloud accounts for Assessments.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: Assessments
---
# Introduction

In order to utilize the workload assessment feature available in the **Assessments** product offering, you must onboard your cloud accounts in the platform in a defined way. It's very similar to the [standard way of onboarding cloud accounts](doc:onboarding) , but there are a few additional steps that must be followed in order to enable the platform to properly run an assessment on your cloud resources. 

These unique steps are explained below, but can be summarized briefly as:

1. It's recommended to select the **Assessment** access type during the onboarding process and deploy the right template.
2. **Configure** the cloud account after onboarding to enable access permissions.

To learn about the general steps for onboarding cloud accounts in the platform, you can also refer to our full documentation in the [onboarding](doc:onboarding)  section of this website.

> 🚧 Note:
>
> As of **August 2023** the first point above is true -- however, in future updates there will be notable differences between the *Assessment* and *Assessment + Governance* options relating to assessments. This user guide will be updated accordingly at that time.

# Overview of Cloud Account Onboarding

In order to utilize the cloud governance capabilities of the platform, you have to integrate your cloud accounts with it. This involves setting up the prerequisites in your cloud account and then providing cloud account related information in the platform for integration. Once you complete these steps, you will be able to govern your cloud resources against our OSCAR cloud governance pillars.

We'll cover the process briefly here and provide links to Assessment-specific onboarding user guides, but for more information on each stage of the onboarding process please refer to our full onboarding user guides for each supported cloud platform.

## Pre-Onboarding and Prerequisites

Before you can onboard any cloud accounts into Test Customer 1 and run assessments on them, there are certain prerequisites that must be configured in those cloud accounts. Put simply, the proper access permissions for Test Customer 1 must be setup in your cloud accounts first.

We've provided brief, high-level summaries of these requirements below for Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP) cloud accounts. 

The full step-by-step instructions for configuring prerequisites for Assessments can be found in the following user guides in this section for [AWS](https://docs.corestack.io/docs/aws-onboarding-prerequesites-for-corestack-assessments), [Azure](https://docs.corestack.io/docs/azure-onboarding-prerequisites-for-corestack-assessments), and [GCP](https://docs.corestack.io/docs/gcp-onboarding-prerequisites-for-corestack-assessments), respectively.

### AWS prerequisites

For **AWS Accounts**, you will have to create an **IAM Role** for Test Customer 1 with necessary access permissions for  *Assessment + Governance* to be performed for that account. Test Customer 1 provides ready-made templates that can be used for this purpose which have appropriate access permissions built-in as part of the templates.

### Azure prerequisites

For **Azure Subscriptions**, you will have to create an **App Registration** for Test Customer 1 and then provide appropriate role assignment for that App for *Assessment + Governance* to be performed for that subscription.

### GCP prerequisites

For **GCP Projects**, you will have to create either a **user account** or **service account** for Test Customer 1 and then provide appropriate roles for the user account or service account for *Assessment + Governance* to be performed for that project.

## Onboarding Steps

Once you set up the prerequisites in your cloud account and retrieve the required information from the cloud console, you can initiate the onboarding process in Test Customer 1. It's a relatively straightforward process to onboard your cloud account into Test Customer 1, provided the prerequisites are taken care of.

You can follow the simple in-app guided workflow for the onboarding process for the supported cloud accounts. Please ensure you have the information explained in the pre-onboarding sections in hand before initiating the onboarding process.

### Enable 'Assessment + Governance' for Assessments Onboarding

While there are many steps for onboarding a new cloud account so that it's ready for Test Customer 1 Assessments, the most important step to take note of is selecting the **Assessment + Governance** option under the **Access Type** section during the onboarding process in the Test Customer 1 application. You *must* select this option in order to enable the full Test Customer 1 Assessment experience in Test Customer 1.

The **Assessment + Governance** option allows Test Customer 1 to use the read and write permissions necessary to properly scan and validate your cloud workloads.

From here, you can proceed normally through the rest of the onboarding process.

For more information on the onboarding process -- and the relevant Assessments requirements -- for each cloud provider, please refer to our other onboarding guides in this section for [AWS](https://docs.corestack.io/docs/aws-onboarding-for-corestack-assessments), [Azure](https://docs.corestack.io/docs/azure-onboarding-for-corestack-assessments), and [GCP](https://docs.corestack.io/docs/gcp-onboarding-for-corestack-assessments).

## Post-Onboarding Steps

Once you've finished onboarding your cloud accounts into the platform, you can then start taking advantage of all the discovery and governance related features available to you now that your accounts are integrated with the platform.

This includes running assessments, generating performance reports, setting up alerts, and more.
