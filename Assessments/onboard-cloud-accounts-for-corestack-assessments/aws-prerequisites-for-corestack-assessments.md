---
title: AWS Prerequisites for Assessments
excerpt: >-
  Learn about the onboarding prerequesites for onboarding AWS cloud accounts for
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

There are certain settings and prerequisites that need to be configured in your AWS account before it can be fully onboarded into the platform. Primarily, this involves creating an Identity Access Management (IAM) Role for the platform and providing it with the necessary permissions.

There are **two ways** users can authorize the platform to access their AWS cloud accounts:

1. Assume an **Amazon Resource Name (ARN) role** <mark>***(Recommended)***</mark>
2. Provide access manually through a **secret key**

In this user guide, we'll walk you through the steps for each of these approaches and what steps you need to take to properly prep things for Assessments.

> 📘 Note:
>
> We recommend using the first approach -- **assuming an ARN role** -- because all the required permissions can be created automatically by using CloudFormation templates in AWS.
>
> The second method involves manually enabling all the necessary permissions, which will work just as well but usually takes more time and effort.

# Prerequisites for Assuming an ARN Role

The first method of providing the platform with access to your AWS cloud account involves using a **CloudFormation** template in your AWS portal. It will take care of creating an IAM Role for the platform and assign the required permissions automatically. We recommend using this method since it takes care of everything in an automated way using templates.

When onboarding a new cloud account in the platform, the associated AWS IAM role must be created with one of the following access permissions:

* For **Assessments**: Read-Only Access
* For **Assessments & AWS Sync**: Read-Only + AWS Sync Access

The platform simplifies this process by providing CloudFormation Templates that will take care of creating an IAM Role and assigning the necessary permissions automatically within your AWS cloud environment.

**Note:** For lists of the required permissions that will be created by each template, please refer to [this section](https://docs.corestack.io/docs/aws-prerequesites-for-corestack-assessments#permissions-created-after-the-template-runs) at the end of this user guide.

Based on the type of access you wish to provide for the platform, you can use one of the AWS S3 storage bucket URLs provided below to get the appropriate pre-configured CloudFormation template, then run it from your AWS portal.

1. [S3 URL with Template for Test Customer 1 Assessment (Read-Only Access)](https://corestack-cfn.s3.amazonaws.com/AWS_Onboarding_CompassBundle_ReadTemplate.json)
2. [S3 URL with Template for Test Customer 1 Assessment (Read-Only + Sync with AWS WAF)](https://corestack-cfn.s3.amazonaws.com/AWS_Onboarding_CompassBundle_ReadTemplateWith_WAFSync.json)

**Before you can run any of the templates in AWS, you must have the following permissions shown below:**

* IAMFullAccess
* AmazonSNSFullAccess
* AWSCloudFormationFullAccess
* IAMAcessAnalyzerFullAccess

![](https://files.readme.io/0c712b7-image.png)

<Image align="center" src="https://files.readme.io/a739cc42d566b1d91ebddc58d4e8b7a448fefdb826c09a5c24a589b04a386312-a10.png" />

## How to run the CloudFormation template in AWS

To run the CloudFormation template in AWS after downloading one from the links above, first log in to your AWS portal and navigate to:

**CloudFormation > Stacks > Create stack**

Click on **“Create stack.”** Then follow the steps below.

<Image align="center" src="https://files.readme.io/9ec8eb8-image.png" />

1. **Specify the template:** Paste the S3 URL from above pointing to your chosen CloudFormation template to create a user that can access your AWS Account from Test Customer 1.

<Image align="center" src="https://files.readme.io/63ba58f-image.png" />

2. **Specify stack details:** Enter the following details for the stack…

* **Stack name** (Provide any name based on your requirements)
* **External ID** (Can be any word or number you and the third-party account agree on)
* **Role name** (Provide any name based on your requirements)

> 📘 Note:
>
> The **External ID** is a unique ID created for each Test Customer 1 customer. Hence to get the ID for your account, please reach out to **[support@corestack.io.](mailto:support@corestack.io.)**
>
> The support channel is available 24/7 and you can typically expect a response within 2 hours.

<Image align="center" border={true} src="https://files.readme.io/02f909e-a1.png" className="border" />

> 🚧 Important note for the Assessments + Automation (Read-Write Access) option:
>
> In the **Create Stack** section, make sure to set **‘IncludeBudgetPolicy,’ ‘IncludeGuardrailPolicy,’** and **‘IncludeInspectoryPolicy’** to True.
>
> If these are set to **False,** some other features might not work.

<Image align="center" src="https://files.readme.io/516261e-image.png" />

3. **Configure stack options:** Leave these fields blank and proceed.

<Image align="center" src="https://files.readme.io/80d5fc9-image.png" />

4. Review the details, then **check the acknowledgement box** shown in the image below before finally clicking on **Create stack** when you’re ready.

* **“I acknowledge that AWS CloudFormation might create IAM resources with custom names.”**

<Image align="center" src="https://files.readme.io/f8874a7-image.png" />

> ❗️ Warning about possible errors:
>
> If you encounter an error saying the role or the policy already exists, you will need to first delete the old role and policy before you can run one of the templates provided by Test Customer 1.
>
> Then, you'll need to re-run the CloudFormation template from the start.
>
> You can refer to the [sections below](https://docs.corestack.io/docs/aws-prerequesites-for-corestack-assessments#how-to-delete-the-corestackconfigrole-role) for steps on how to do this.

After the stack has been created, it will be visible when you go to the **CloudFormation > Stack list** area in your AWS cloud portal.

5. **Click on the newly created stack,** then go to the output and copy the below details. You will need these details later when onboarding the AWS cloud account into Test Customer 1.

* **Role ARN:** The Amazon Resource Name (ARN) for the new IAM Role.
* **External ID:** The external ID can be any word or number that is agreed upon between you and the third-party account.
* **Require MFA:** Enable this option to indicate whether the role is restricted with multi-factor authentication (MFA)

> 👍 Ready for onboarding:
>
> After copying the required details listed **above** from the CloudFormation template's output, you should have all the details needed to begin onboarding your AWS cloud account into Test Customer 1.
>
> To begin the onboarding process, please refer to our [AWS onboarding for Assessments](https://docs.corestack.io/docs/aws-onboarding-for-corestack-assessments) user guide.

## How to delete a role if an error says it already exists

If you encounter an error that says, for example, the _**CorestackConfigRole**_ role already exists in your AWS account, then you will have to delete it before you can run any of the CloudFormation templates provided in this user guide.

If you don't encounter this error message, then you can skip this section.

To do this, please follow the below steps:

1. Go to **IAM > Role** in the AWS web portal.

<Image align="center" border={true} src="https://files.readme.io/8a0809b-a3.png" className="border" />

2. Search for the exact role name. For example, **“CorestackConfigRole”.**

<Image align="center" border={true} src="https://files.readme.io/c4d65d1-a4.png" className="border" />

3. **Select** the role once it appears, then click on **Delete**. It will ask for confirmation.

<Image align="center" border={true} src="https://files.readme.io/2d30725-image.png" className="border" />

<Image align="center" src="https://files.readme.io/b68cf72-image.png" />

## How to delete a policy if an error says it already exists

If you encounter an error that says, for example, the _**Corestack_SelfservicePolicy**_ policy already exists in your AWS account, then you will have to delete it before you can run any of the CloudFormation templates provided in this user guide.

If you don't encounter this error message, then you can skip this section.

To do this, please follow the below steps:

1. Go to **IAM > Policies** in the AWS web portal.

<Image align="center" src="https://files.readme.io/17facf0-image.png" />

2. Search for the policy name. For example, **“Test Customer 1_SelfservicePolicy”.**

<Image align="center" src="https://files.readme.io/884dc56-image.png" />

3. **Select** the policy once it appears, then click on **Action**. You’ll see an option for **Delete** – click it.

<Image align="center" src="https://files.readme.io/d180d68-image.png" />

4. It will ask for confirmation – proceed by clicking on **Delete**.

<Image align="center" src="https://files.readme.io/6257c17-image.png" />

5. If done correctly, you should see a message confirming the policy was deleted successfully.

<Image align="center" src="https://files.readme.io/d05bd3a-image.png" />

# Prerequisites for using an existing user and secret key

The second method of providing Test Customer 1 with access to your AWS cloud account involves using an **existing user with a secret key**.  For this option, you will need to add the required permissions manually in your AWS account.

> 📘 Note:
>
> As a reminder, Test Customer 1 recommends using the **assume an ARN role** approach described in the [previous section](https://docs.corestack.io/docs/aws-prerequesites-for-corestack-assessments#prerequisites-for-assuming-an-arn-role), but taking the manual approach described here will also work.

To see which permission names will be required depending on your desired access level, please refer to the table of permissions shown at the end of this user guide in the [Permissions created after the template runs](https://docs.corestack.io/docs/aws-prerequesites-for-corestack-assessments#permissions-created-after-the-template-runs) section.

## How to add permissions manually in AWS

For cases where permissions need to be added manually, you can perform the following steps for each individual permission.

We'll provide an example below of what steps you should follow -- but please note that **you'll need to perform the same set of steps for each permission you need to add.**

For example, let's say we have to add a permission for the policy **“WellArchitectedConsoleFullAccess”.**

Start by navigating to **IAM > Users > Add Permission** in the AWS portal:

1. Click **Attach existing policy directly**
2. Search for _“WellArch”_
3. Select the permission title -- in this case, “_WellArchitectedConsoleFullAccess”_
4. Click **Next: Review**
5. The permission should now be added to that account.  

<Image align="center" border={true} src="https://files.readme.io/305cc816cec492765752eaf1d300fea04f48c68d99d1575e71b2ca816770df60-p1.png" className="border" />

  

<Image align="center" border={true} src="https://files.readme.io/3028d4fd7dd91873a31b92d3181b8f47a9ea540da0a71bf4d3db845e2e6311ac-p2.png" className="border" />

Again, you'll want to repeat this process for each required permission.

## How to get the Access and Secret keys from the AWS portal

If you want to choose the option to use an access and secret key from AWS to grant access to Test Customer 1, then first you need to retrieve those values from your AWS account.

Follow these steps to get that info:

1. First, **log in to your AWS portal.**
2. Next, navigate to **IAM > Users.**

<Image align="center" src="https://files.readme.io/7a7ca2c-image.png" />

<Image align="center" src="https://files.readme.io/ebb312a-image.png" />

3. Select any user, then go to **Security Credentials.**

<Image align="center" src="https://files.readme.io/5a2f023-image.png" />

4. Click on the **Create Access Key** button under Access Keys.

![](https://files.readme.io/73c549e-image.png)

5. The **Access Key** and **Secret Key** should be displayed, and you should also be able to download the .json file if you wish.

Currently, you should only be able to create a maximum of 2 Access and Secret keys for any single IAM user.

![](https://files.readme.io/a642044-image.png)

> 👍 Ready for onboarding:
>
> After copying the required **Access key** and **Secret key** mentioned above, you should have all the details needed to begin onboarding your AWS cloud account into Test Customer 1.
>
> To begin the onboarding process, please refer to our [AWS onboarding for Assessments](https://docs.corestack.io/docs/aws-onboarding-for-corestack-assessments) user guide.

# Permissions created after the template runs

Below are the permissions that will be assigned to the role created in AWS based on which CloudFormation template you choose to use.

If you decide to use the manual approach for assigning permissions in AWS, you can also use the below tables as a reference for which permissions need to be added based on your desired access level (i.e. Read-Only, Read-Write, etc.):

## For [S3 URL with Template for Assessments (Read-Only Access):](https://corestack-cfn.s3.amazonaws.com/AWS_Onboarding_CompassBundle_ReadTemplate.json)

<details>
  <summary>Click to expand permissions table for Read-Only access</summary>

  <Table align={["left"]}>
    <thead>
      <tr>
        <th>
          Permissions (Read-Only)
        </th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <td>
          "access-analyzer:List\*",
          "acm:DescribeCertificate",
          "acm:GetCertificate",
          "acm:ListCertificates",
          "acm:ListTagsForCertificate",
          "apigateway:GET",
          "application-autoscaling:DescribeScheduledActions",
          "autoscaling:Describe\_",
          "backup:ListBackupVaults",
          "batch:Describe\_",
          "clouddirectory:DescribeDirectories",
          "clouddirectory:GetDirectory",
          "clouddirectory:ListDirectories",
          "cloudformation:DescribeStacks",
          "cloudformation:GetStackPolicy",
          "cloudformation:GetTemplate",
          "cloudformation:ListStackResources",
          "cloudformation:ListStacks",
          "cloudfront:Get\_",
          "cloudfront:List\_",
          "cloudhsm:Describe\_",
          "cloudhsm:List\_",
          "cloudtrail:DescribeTrails",
          "cloudtrail:Get\_",
          "cloudtrail:ListTrails",
          "cloudwatch:Describe\_",
          "cloudwatch:GetDashboard",
          "cloudwatch:ListDashboards",
          "cloudwatch:GetMetricData",
          "codeartifact:DescribeDomain",
          "codepipeline:List",
          "cognito-identity:Describe\_",
          "cognito-identity:Get\_",
          "cognito-user:List\_",
          "cognito-user:Describe\_",
          "config:DescribeConfigurationRecorderStatus",
          "datapipeline:DescribePipelines",
          "datapipeline:GetPipelineDefinition",
          "datapipeline:ListPipelines",
          "directconnect:Describe\_",
          "dms:Describe'\_",
          "dynamodb:Describe\_",
          "dynamodb:List\_",
          "dynamodb:ListTagsOfResource",
          "ec2:Describe\_",
          "ec2:GetEbsEncryptionByDefault",
          "ec2:MonitorInstances",
          "ecr:BatchGetImage",
          "ecr:BatchImportUpstreamImage",
          "ecr:DescribeRepositories",
          "ecr:GetLifecyclePolicy",
          "ecr:GetLifecyclePolicyPreview",
          "ecr-public:GetRepositoryCatalogData",
          "ecs:Describe\_",
          "ecs:List\_",
          "eks:Describe\_",
          "eks:List\_",
          "elasticache:Describe\_",
          "elasticbeanstalk:Describe\_",
          "elasticfilesystem:Describe\_",
          "elasticloadbalancing:Describe\_",
          "elasticmapreduce:Describe\_",
          "elasticmapreduce:List\_",
          "es:Describe\_",
          "es:ListDomainNames",
          "glacier:Describe\_",
          "glacier:List\_",
          "guardduty:Describe\_",
          "guardduty:List\_",
          "iam:Get\_",
          "iam:List\_",
          "iam:SimulatePrincipalPolicy",
          "iot:DescribeThing",
          "iot:ListThings",
          "inspector:Describe\_",
          "inspector:List\_",
          "kafka:Describe\_",
          "kafka:List\_",
          "kinesis:Describe\_",
          "kinesis:Get\_",
          "kinesis:List\_",
          "kms:Get\_",
          "kms:List\_",
          "lambda:Get\_",
          "lambda:List\_",
          "lightsail:Get\_",
          "logs:Describe\_",
          "logs:GetLogEvents",
          "mgh:DescribeApplicationState",
          "mgh:ListApplicationStates",
          "mq:DescribeBroker",
          "mq:ListBrokers",
          "opsworks:Describe\_",
          "organizations:Describe\_",
          "organizations:List\_",
          "qldb:DescribeLedger",
          "quicksight:Describe\_",
          "quicksight:List\_",
          "rds:Describe\_",
          "rds:List\_",
          "redshift:Describe\_",
          "route53:Get\_",
          "route53:List\_",
          "s3:GetAccountPublicAccessBlock",
          "s3:GetBucketACL",
          "s3:GetBucketLocation",
          "s3:GetBucketLogging",
          "s3:GetBucketNotification",
          "s3:GetBucketPolicy",
          "s3:GetBucketPublicAccessBlock",
          "s3:GetBucketTagging",
          "s3:GetBucketVersioning",
          "s3:GetLifecycleConfiguration",
          "s3:GetNotificationConfiguration",
          "s3:GetEncryptionConfiguration",
          "s3:HeadBucket",
          "s3:ListAllMyBuckets",
          "s3:ListBucket",
          "sdb:DomainMetadata",
          "sdb:ListDomains",
          "servicecatalog:Describe\_",
          "servicecatalog:List\_",
          "secretsmanager:List\_",
          "secretsmanager:Describe\_",
          "sheild:DescribeProtection",
          "sheild:ListProtections",
          "sns:GetSnsTopic",
          "sns:GetSubscriptionAttributes",
          "sns:GetTopicAttributes",
          "sns:ListSubscriptionsByTopic",
          "sns:ListTopics",
          "sqs:GetQueueAttributes",
          "sqs:ListQueues",
          "ssm:Describe\_",
          "ssm:Get\_",
          "ssm:List\_",
          "storagegateway:Describe\_",
          "storagegateway:List\_",
          "swf:List\_",
          "waf:Get\_",
          "waf:List\_",
          "waf-regional:Get\_",
          "waf-regional:List\_",
          "wafv2:Get\_",
          "wafv2:List\_",
          "workmail:Describe\_",
          "workmail:List\_",
          "workspaces:Describe\_"
        </td>
      </tr>
    </tbody>
  </Table>
</details>

## For [S3 URL with Template for Assessments (Read-Only + Sync with AWS WAF):](https://corestack-cfn.s3.amazonaws.com/AWS_Onboarding_CompassBundle_ReadTemplateWith_WAFSync.json)

<details>
  <summary>Click to expand permissions table for Read-Only + Sync with AWS WAF access</summary>

  <Table align={["left"]}>
    <thead>
      <tr>
        <th>
          Permissions (Read-Only + Assessment, sync with AWS WAF)
        </th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <td>
          "access-analyzer:List\*",
          "acm:DescribeCertificate",
          "acm:GetCertificate",
          "acm:ListCertificates",
          "acm:ListTagsForCertificate",
          "apigateway:GET",
          "application-autoscaling:DescribeScheduledActions",
          "autoscaling:Describe\_",
          "backup:ListBackupVaults",
          "batch:Describe\_",
          "clouddirectory:DescribeDirectories",
          "clouddirectory:GetDirectory",
          "clouddirectory:ListDirectories",
          "cloudformation:DescribeStacks",
          "cloudformation:GetStackPolicy",
          "cloudformation:GetTemplate",
          "cloudformation:ListStackResources",
          "cloudformation:ListStacks",
          "cloudfront:Get\_",
          "cloudfront:List\_",
          "cloudhsm:Describe\_",
          "cloudhsm:List\_",
          "cloudtrail:DescribeTrails",
          "cloudtrail:Get\_",
          "cloudtrail:ListTrails",
          "cloudwatch:Describe\_",
          "cloudwatch:GetDashboard",
          "cloudwatch:ListDashboards",
          "cloudwatch:GetMetricData",
          "codeartifact:DescribeDomain",
          "codepipeline:List",
          "cognito-identity:Describe\_",
          "cognito-identity:Get\_",
          "cognito-user:List\_",
          "cognito-user:Describe\_",
          "config:DescribeConfigurationRecorderStatus",
          "datapipeline:DescribePipelines",
          "datapipeline:GetPipelineDefinition",
          "datapipeline:ListPipelines",
          "directconnect:Describe\_",
          "dms:Describe\_",
          "dynamodb:Describe\_",
          "dynamodb:List\_",
          "dynamodb:ListTagsOfResource",
          "ec2:Describe\_",
          "ec2:GetEbsEncryptionByDefault",
          "ec2:MonitorInstances",
          "ecr:BatchGetImage",
          "ecr:BatchImportUpstreamImage",
          "ecr:DescribeRepositories",
          "ecr:GetLifecyclePolicy",
          "ecr:GetLifecyclePolicyPreview",
          "ecr-public:GetRepositoryCatalogData",
          "ecs:Describe\_",
          "ecs:List\_",
          "eks:Describe\_",
          "eks:List\_",
          "elasticache:Describe\_",
          "elasticbeanstalk:Describe\_",
          "elasticfilesystem:Describe\_",
          "elasticloadbalancing:Describe\_",
          "elasticmapreduce:Describe\_",
          "elasticmapreduce:List\_",
          "es:Describe\_",
          "es:ListDomainNames",
          "glacier:Describe\_",
          "glacier:List\_",
          "guardduty:Describe\_",
          "guardduty:List\_",
          "iam:Get\_",
          "iam:List\_",
          "iam:SimulatePrincipalPolicy",
          "iot:DescribeThing",
          "iot:ListThings",
          "inspector:Describe\_",
          "inspector:List\_",
          "kafka:Describe\_",
          "kafka:List\_",
          "kinesis:Describe\_",
          "kinesis:Get\_",
          "kinesis:List\_",
          "kms:Get\_",
          "kms:List\_",
          "lambda:Get\_",
          "lambda:List\_",
          "lightsail:Get\_",
          "logs:Describe\_",
          "logs:GetLogEvents",
          "mgh:DescribeApplicationState",
          "mgh:ListApplicationStates",
          "mq:DescribeBroker",
          "mq:ListBrokers",
          "opsworks:Describe\_",
          "organizations:Describe\_",
          "organizations:List\_",
          "qldb:DescribeLedger",
          "quicksight:Describe\_",
          "quicksight:List\_",
          "rds:Describe\_",
          "rds:List\_",
          "redshift:Describe\_",
          "route53:Get\_",
          "route53:List\_",
          "s3:GetAccountPublicAccessBlock",
          "s3:GetBucketACL",
          "s3:GetBucketLocation",
          "s3:GetBucketLogging",
          "s3:GetBucketNotification",
          "s3:GetBucketPolicy",
          "s3:GetBucketPublicAccessBlock",
          "s3:GetBucketTagging",
          "s3:GetBucketVersioning",
          "s3:GetLifecycleConfiguration",
          "s3:GetNotificationConfiguration",
          "s3:GetEncryptionConfiguration",
          "s3:HeadBucket",
          "s3:ListAllMyBuckets",
          "s3:ListBucket",
          "sdb:DomainMetadata",
          "sdb:ListDomains",
          "servicecatalog:Describe\_",
          "servicecatalog:List\_",
          "secretsmanager:List\_",
          "secretsmanager:Describe\_",
          "sheild:DescribeProtection",
          "sheild:ListProtections",
          "sns:GetSnsTopic",
          "sns:GetSubscriptionAttributes",
          "sns:GetTopicAttributes",
          "sns:ListSubscriptionsByTopic",
          "sns:ListTopics",
          "sqs:GetQueueAttributes",
          "sqs:ListQueues",
          "ssm:Describe\_",
          "ssm:Get\_",
          "ssm:List\_",
          "storagegateway:Describe\_",
          "storagegateway:List\_",
          "swf:List\_",
          "waf:Get\_",
          "waf:List\_",
          "waf-regional:Get\_",
          "waf-regional:List\_",
          "wafv2:Get\_",
          "wafv2:List\_",
          "workmail:Describe\_",
          "workmail:List\_",
          "workspaces:Describe\_"
          "wellarchitected:AssociateLenses",
          "wellarchitected:CreateMilestone",
          "wellarchitected:CreateWorkload",
          "wellarchitected:DisassociateLenses",
          "wellarchitected:UpdateAnswer"
        </td>
      </tr>
    </tbody>
  </Table>
</details>

# Next steps

Now that you understand how to create the necessary roles and permissions in your AWS environment to onboard your AWS cloud account into Test Customer 1 so that you can fully utilize Test Customer 1 Assessments, you can proceed to the [AWS onboarding for Test Customer 1 Assessments](https://docs.corestack.io/docs/aws-onboarding-for-corestack-assessments) user guide.
