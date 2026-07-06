---
title: AWS Onboarding for Assessments
excerpt: >-
  Learn how to onboard your AWS cloud accounts to be compatible with
  Assessments.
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

Once you've finished configuring all the necessary prerequisites in your AWS environment, you're ready to onboard your AWS cloud account(s) into Test Customer 1.

Onboarding is done from within the Test Customer 1 application. While the specific onboarding steps may differ slightly depending on which type of cloud account(s) you want to onboard, in general the process is the same for AWS cloud accounts.

In this user guide, we'll walk you through the onboarding steps for different AWS cloud account types and explain what specific actions must be taken in order to properly enable Test Customer 1 Assessments.

> 🚧 Before you start:
>
> If you haven't yet completed the required prerequisite configurations in your AWS cloud environment, please refer to our [AWS Prerequisites for Assessments](doc:aws-prerequisites-for-corestack-assessments) user guide, complete the necessary steps, then return to this user guide.

# Onboard your AWS cloud account by assuming a role as a Member Account

To proceed with onboarding your AWS cloud account into Test Customer 1 using the Assume Role method for an AWS Member Account, please follow these steps.

> 📘 Note:
>
> AWS has updated the term for **Member Accounts** from the former **Linked Accounts**.
>
> Some areas in the Test Customer 1 UI might still use the term "Linked Account." Please take note of this for your own awareness while we work to update the UI. Thank you!

1. First, navigate to the **Account Governance** dashboard view in Test Customer 1 and click on **Add New**.
2. Select **AWS**, and click on **Get Started**.

![](https://files.readme.io/fc4618f-compass-19.png)

3. Under _Access type_, you can select **Assessment** or **Assessment + Governance**. We recommend selecting _Assessment_ since it will allow you to run Test Customer 1 Assessments (with AWS assessment sync) while only providing Test Customer 1 with the minimum levels of access. Selecting _Assessment + Governance_ will provide the same experience and functionality as _Assessment_.

> 🚧 Note:
>
> As of **August 2023** the above statement is true -- however, in future updates there will be notable differences between the _Assessment_ and _Assessment + Governance_ options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

4. Select the **Linked Account** option under _Account Type_, then select your **AWS Environment preference** (Standard vs. Gov Cloud), then choose **Assume Role** under _Authentication Protocol_.

![](https://files.readme.io/82336cd-compass-20.png)

![](https://files.readme.io/d891c91-compass-21.png)

5. Fill in the details saved earlier from the AWS console outputs:

* **Role ARN:** The Amazon Resource Name (ARN) of IAM Role.
* **External ID:** The external ID can be any word or number that is agreed upon between you and the third-party account.
* **Require MFA:** Enable this to indicate if the role is restricted with multi-factor authentication (MFA).

![](https://files.readme.io/05c5f68-compass-22.png)

After some time, the details will be validated and the account will be added in Test Customer 1.

# Onboard your AWS cloud account by assuming a role as a Management Account

To proceed with onboarding your AWS cloud account into Test Customer 1 using the **Assume Role** method for an AWS Management Account, please follow these steps.

> 📘 Note:
>
> AWS has updated the term for **Management Accounts** from the former **Master Accounts**.
>
> Some areas in the Test Customer 1 UI might still use the term "Master Account." Please take note of this for your own awareness while we work to update the UI. Thank you!

1. First, navigate to the **Account Governance** dashboard view in Test Customer 1 and click on **Add New**.
2. Select **AWS**, and click on **Get Started**.

![](https://files.readme.io/e9780ea-compass-24.png)

3. Under _Access type_, you can select **Assessment** or **Assessment + Governance**. We recommend selecting _Assessment_ since it will allow you to run Test Customer 1 Assessments (with AWS assessment sync) while only providing Test Customer 1 with the minimum levels of access. Selecting _Assessment + Governance_ will provide the same experience and functionality as _Assessment_.

> 🚧 Note:
>
> As of **August 2023** the above statement is true -- however, in future updates there will be notable differences between the _Assessment_ and _Assessment + Governance_ options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

4. Select the **Master Account** option under _Account Type_, then select your **AWS Environment preference** (Standard vs. Gov Cloud), then choose **Assume Role** under _Authentication Protocol_.

![](https://files.readme.io/0eeffe4-compass-25.png)

![](https://files.readme.io/bd0e324-compass-26.png)

5. Fill in the details saved earlier from the AWS console outputs:

* **Role ARN:** The Amazon Resource Name (ARN) of IAM Role.
* **External ID:** The external ID can be any word or number that is agreed upon between you and the third-party account.
* **Require MFA:** Enable this to indicate if the role is restricted with multi-factor authentication (MFA).
* **Bucket Name:** Specify the S3 Bucket name that is configured in your account to get the  
  detailed billing data.
* **Cost Report Format:** Select whichever option works best for you.

![](https://files.readme.io/2244363-compass-27.png)

After some time, the details will be validated and the account will be added in Test Customer 1.

# Onboarding an AWS cloud account as a Management Account using an access key and secret key

Follow the below steps to onboard an AWS cloud account into Test Customer 1 as a Management Account using an access key and secret key.

> 📘 Note:
>
> AWS has updated the term for **Management Accounts** from the former **Master Accounts**.
>
> Some areas in the Test Customer 1 UI might still use the term "Master Account." Please take note of this for your own awareness while we work to update the UI. Thank you!

First, navigate to the **Account Governance** page in Test Customer 1, then click on **Add New.**

1. Select the account type, then click on **Start Now.**
2. Choose **AWS** as the cloud account option, then click on **Get Started.**
3. Under _Access type_, you can select **Assessment** or **Assessment + Governance**. We recommend selecting _Assessment_ since it will allow you to run Test Customer 1 Assessments (with AWS assessment sync) while only providing Test Customer 1 with the minimum levels of access. Selecting _Assessment + Governance_ will provide the same experience and functionality as _Assessment_.

> 🚧 Note:
>
> As of **August 2023** the above statement is true -- however, in future updates there will be notable differences between the _Assessment_ and _Assessment + Governance_ options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

4. Select **Master Account** as the **Account type** based on your preferences, then click on **Next.**
5. Fill in the **Access key, Secret Key**, and any other required information, then click on _Validate._
6. After validation is completed, the **Advanced Settings** will be displayed. Fill out these fields according to your preferences, and click **I’m Done.**

You should see a confirmation message once done.

# Onboarding an AWS cloud account as a Member Account using an access key and secret key

Follow the below steps to onboard an AWS cloud account into Test Customer 1 as a Member Account using an access key and secret key.

> 📘 Note:
>
> AWS has updated the term for **Member Accounts** from the former **Linked Accounts**.
>
> Some areas in the Test Customer 1 UI might still use the term "Linked Account." Please take note of this for your own awareness while we work to update the UI. Thank you!

First, navigate to the [Account Governance](https://discover.corestack.io/provider/services/accountdashboard) page in Test Customer 1, then click on **Add New.**

1. Select the account type, then click on **Start Now.**
2. Choose **AWS** as the cloud account option, then click on **Get Started.**
3. Under _Access type_, you can select **Assessment** or **Assessment + Governance**. We recommend selecting _Assessment_ since it will allow you to run Test Customer 1 Assessments (with AWS assessment sync) while only providing Test Customer 1 with the minimum levels of access. Selecting _Assessment + Governance_ will provide the same experience and functionality as _Assessment_.

> 🚧 Note:
>
> As of **August 2023** the above statement is true -- however, in future updates there will be notable differences between the _Assessment_ and _Assessment + Governance_ options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

4. Select **Linked Account** for the _Account Type_, then click on **Next.**
5. Fill in the **Access key, Secret Key**, and any other required information, then click on **Validate.**
6. After validation is completed, the **Advanced Settings** will be displayed. Fill out these fields according to your preferences, and click **I’m Done.**

You should see a confirmation message once done.
