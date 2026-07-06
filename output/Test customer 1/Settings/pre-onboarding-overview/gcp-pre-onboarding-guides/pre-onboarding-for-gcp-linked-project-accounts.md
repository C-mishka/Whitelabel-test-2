---
title: Pre-Onboarding for GCP Linked Project Accounts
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
  uri: Settings
---
# Introduction

This user guide will explain how to perform the pre-onboarding steps required for onboarding a GCP Linked Project account into Test Customer 1.

# Pre-onboarding (Read-Only)

There are certain prerequisites that need to be set up in your GCP project before it can be onboarded into the platform.

1. We need to onboard a GCP Billing account before proceeding to onboard the Linked project.
2. All the costs will be fetched from the billing account and the metadata sync for all the projects linked to this billing account will take 24 hours to be completed.

> 📘 Note:
>
> * The sync of the cost data will take **24 hours** to reflect in the platform.
> * We will be able to onboard the linked project account only **after** the sync is completed.

## API Access

* In GCP, enable API Access for the Cloud Resource Manager API, Recommender API, Cloud Billing API, and Compute Engine API in the **API & Services – Library** screen.

## Pre-Onboarding Steps in GCP Console

Perform the following steps to onboard GCP Linked Project - Read-Only Access:

1. Sign in to the GCP console: [https://console.cloud.google.com](https://console.cloud.google.com).
2. Sign in to your organization’s cloud account with a user ID and a password.
3. Click the icon for **Command Line Interface** as shown in the image below.

<Image align="center" border={true} src="https://files.readme.io/f159c21-img3.png" className="border" />

4. On the Cloud Shell Terminal screen, clone the GitHub repository by running the below command in a specific folder.  
   `git clone https://github.com/corestacklabs/Onboarding_Templates.git`

<Image align="center" border={true} src="https://files.readme.io/b50c41d-img5.png" className="border" />

The repo is now downloaded.

5. To switch to a particular directory, use the command provided below.  
   `cd Onboarding_Templates/GCP/Assesment-module-proj/core/`

<Image align="center" border={true} src="https://files.readme.io/a4f69ac-MicrosoftTeams-image.png" className="border" />

Before starting, be sure to collect the following values that will be requested when `run.sh` is executed:

* Project ID
* The service account email that is created during the onboarding of a Billing account.
* Role ID (Optional)

To get the Project ID, click on the drop-down menu before the search box.

<Image align="center" border={true} src="https://files.readme.io/0670d11-image.png" className="border" />

You should see the Project ID in the ID section. Select and copy it.

<Image align="center" border={true} src="https://files.readme.io/0c2645e-image.png" className="border" />

To get the email ID for the service account, navigate to the IAM section and search for the service account by name: for example, _“$serviceaccount_abcd@$project_id.iam.gserviceaccount.com”_, then copy the email ID.

<Image align="center" border={true} src="https://files.readme.io/38f64d5-image.png" className="border" />

The Role ID will only be requested if you enter ‘No’ for the “Assign predefined role” condition. Since it requires a user input, be sure to follow the regular expression rules: `"^[a-zA-Z0-9_\\.]{3,64}$"`

## Executing Terraform in the Cloud Shell console

Next, start the Cloud Shell console and navigate to the following directory:  
`cd Onboarding_Templates/GCP/Assesment-module-proj/core`

![](https://files.readme.io/0ddaee9-image.png)

After this, run the following command in the directory:

`chmod +x run.sh`

This will make the script executable by the user.

![](https://files.readme.io/ecff0b7-image.png)

Next, run the following command:

`sh run.sh`

You will be asked whether you have the necessary permissions or not as part of the pre-check condition.

If you enter ‘No’, the script will terminate with exit code 0.

![](https://files.readme.io/c9e5309-image.png)

If you enter ‘Yes’, it will ask for further input: Project ID and service account email ID.

![](https://files.readme.io/8c42918-image.png)

After this, users will be asked whether or not they want to provide GCP predefined roles or not:

If you enter ‘Yes’, Terraform will take all the pre-defined roles that can be seen in the following screenshot.

![](https://files.readme.io/0d6bb9f-image.png)

All the provisioning steps will be executed by Terraform, which you can see in the terminal.

![](https://files.readme.io/6df08a7-image.png)

Users will then be prompted to get the vulnerabilities and threats from the GCP console

![](https://files.readme.io/9eb24a3-image.png)

If you enter ‘No’, you will be prompted to give the input for the Role ID, which should follow the regular expression pattern: `"^[a-zA-Z0-9_\\.]{3,64}$"`

This role is configured as part of the least required permissions by the platform to function.

![](https://files.readme.io/bcf0c26-image.png)

The Terraform execution will start, and you should be able to see the execution flow in the terminal.

![](https://files.readme.io/4359784-image.png)

# Pre-onboarding (Read-Write)

There are certain prerequisites that need to be set up in your GCP project before it can be onboarded into the platform.

## API Access

* In GCP, enable API Access for the Cloud Resource Manager API, Recommender API, Cloud Billing API, and Compute Engine API in the **API & Services – Library** screen.

## Pre-Onboarding Steps in GCP Console

1. We need to onboard a GCP Billing account before proceeding to onboard the Linked project.
2. All the costs will be fetched from the billing account and the metadata sync for all the projects linked to this billing account will take 24 hours to be completed.

> 📘 Note:
>
> * The sync of the cost data will take **24 hours** to reflect in the platform.
> * We will be able to onboard the linked project account only **after** the sync is completed.

Perform the following steps to onboard GCP Linked Project - Read-Write Access:

1. Sign in to the GCP console: [https://console.cloud.google.com](https://console.cloud.google.com).
2. Sign in to your organization’s cloud account with a user ID and a password.
3. Click the icon for **Command Line Interface** as shown in the image below.

<Image align="center" border={true} src="https://files.readme.io/05b0ad2-img3.png" className="border" />

4. On the Cloud Shell Terminal screen, clone the GitHub repository by running the below command in a specific folder.  
   `git clone https://github.com/corestacklabs/Onboarding_Templates.git`

![](https://files.readme.io/52871cb-img5.png)

The repo is now downloaded.

Before starting, collect the following details that will be prompted when _**run.sh**_ is executed:

* Project ID
* The service account email that is created during the onboarding of billing account.
* Role ID (optional)

Perform the following steps to onboard a GCP linked project account with Terraform:

To get the project ID, click the dropdown on the left of the **Search** box.

<Image align="center" border={true} src="https://files.readme.io/7b8e4d7-small-a1.png" className="border" />

In the **ID** section, select the **project ID** and copy it.

<Image align="center" border={true} src="https://files.readme.io/beccc1b-small-a2.png" className="border" />

To get the email ID for the service account, navigate to the **IAM** section and search for the service account by name: for example, _“$serviceaccount_abcd@$project_id.iam.gserviceaccount.com”_. Copy the **email ID**.

<Image align="center" border={true} src="https://files.readme.io/2fd74e5-small-a3.png" className="border" />

The Role ID will only be requested if you enter ‘No’ for the “Assign predefined role” condition. Since it requires user input, make sure to follow the regular expression rules: `"^[a-zA-Z0-9_\\.]{3,64}$"`

## Executing Terraform in the Cloud Shell console

Open the cloud console and navigate to the following directory:  
`cd Onboarding_Templates/GCP/Assesment+gov-module-proj/core`

<Image align="center" border={true} src="https://files.readme.io/b4b285b-MicrosoftTeams-image_2.png" className="border" />

Run this command in the directory: `chmod +x run.sh`. This will execute the script.

<Image align="center" border={true} src="https://files.readme.io/362a35a-small-a5.png" className="border" />

Run the command: `sh run.sh`

Type either **yes** or **no** when prompted for the pre-check condition of whether you have the necessary permissions or not.

If you type **no**, the script will terminate with exit code **0**.

<Image align="center" border={true} src="https://files.readme.io/c898d3b-small-a6.png" className="border" />

If you type **yes**, it will ask for further input: the **project ID** and service account **email ID**.

<Image align="center" border={true} src="https://files.readme.io/35089f3-small-a7.png" className="border" />

Type **yes** or **no** when prompted to provide the GCP predefined roles.

If you type **yes**:

The Terraform template will take all the pre-defined roles as shown in the screenshot below.

<Image align="center" border={true} src="https://files.readme.io/b2dd72f-small-a8.png" className="border" />

Check the terminal for all the provisioning steps that will be executed by Terraform.

<Image align="center" border={true} src="https://files.readme.io/693ffc3-small-a9.png" className="border" />

Return to the platform and continue with the onboarding process.

If you type **no**:

When the prompt asks for the assigned custom role, type the role ID in this format: `^[a-zA-Z0-9_\\.]{3,64}$`  
This role is configured as the least permission required by the platform to function.

<Image align="center" border={true} src="https://files.readme.io/53e73ef-small-a10.png" className="border" />

Check the Terraform execution flow in the terminal.

<Image align="center" border={true} src="https://files.readme.io/c305734-small-a11.png" className="border" />

Return to the platform and continue with the onboarding process.

## GCP Billing Impact Due to Onboarding

Refer to the GCP pricing details explained in the table below.

<Table align={["left","left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Area
      </th>

      <th>
        Module
      </th>

      <th>
        Resources Created Through the Platform
      </th>

      <th>
        Pricing
      </th>

      <th>
        References
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        CloudOps
      </td>

      <td>
        Activity Configuration
      </td>

      <td>
        * Cloud Pub/Sub-Topic
        * Subscription
        * Sink Router
      </td>

      <td>
        * _Throughput cost:_* Free up to 10 GB for a billing account and $40 per TB beyond that.
        * _Storage cost:_* $0.27 per GB per month.
        * *Egress cost: **This depends on the egress internet traffic, and costs are consistent with VPC network rates.  
          For details, refer to: [https://cloud.google.com/vpc/network-pricing#vpc-pricing](https://cloud.google.com/vpc/network-pricing#vpc-pricing)
      </td>

      <td>
        [https://cloud.google.com/pubsub/pricing#pubsub](https://cloud.google.com/pubsub/pricing#pubsub)
      </td>
    </tr>

    <tr>
      <td>
        CloudOps
      </td>

      <td>
        Alerts Configuration
      </td>

      <td>
        * Notification Channel
        * Alert Policies
      </td>

      <td>
        * *Alert Policies: **Free of charge.
          **Monitoring:**  
          $0.2580/MB: first 150–100,000 MB.  
          $0.1510/MB: next 100,000–250,000 MB.  
          $0.0610/MB: >250,000 MB.
      </td>

      <td>
        [https://cloud.google.com/stackdriver/pricing#monitoring-pricing-summary](https://cloud.google.com/stackdriver/pricing#monitoring-pricing-summary)
      </td>
    </tr>

    <tr>
      <td>
        SecOps
      </td>

      <td>
        Vulnerability
      </td>

      <td>
        Need to enable GCP Security Command Center (Standard Tier)
      </td>

      <td>
        * *GCP Security Command Center (Standard Tier): **Free of charge.
      </td>

      <td>
        [https://cloud.google.com/security-command-center/pricing#tier-pricing](https://cloud.google.com/security-command-center/pricing#tier-pricing)
      </td>
    </tr>

    <tr>
      <td>
        SecOps
      </td>

      <td>
        Threat Management (Optional)
      </td>

      <td>
        Need to enable GCP Security Command Center (Premium)
      </td>

      <td>
        **GCP Security Command Center (Premium):**  
        If annual cloud spend or commit is less than $15 million, then it's 5% of committed annual cloud spend or actual annual current annualized cloud spend (whichever is higher).
      </td>

      <td>
        [https://cloud.google.com/security-command-center/pricing#tier-pricing](https://cloud.google.com/security-command-center/pricing#tier-pricing)
      </td>
    </tr>

    <tr>
      <td>
        FinOps
      </td>

      <td>
        BigQuery Billing Export
      </td>

      <td>
        Need to enable standard export and create a Dataset
      </td>

      <td>
        * _Storage cost for dataset:_* $0.02 per GB (First 10 GB is free per month).
      </td>

      <td>
        [https://cloud.google.com/bigquery/pricing#storage](https://cloud.google.com/bigquery/pricing#storage)
      </td>
    </tr>

    <tr>
      <td>
        FinOps
      </td>

      <td>
        Scheduled Queries
      </td>

      <td>
        * Daily Scheduled Query
        * Monthly Scheduled Query
        * On-demand Scheduled Query
      </td>

      <td>
        $5 per TB (First 1 TB is free per month).
      </td>

      <td>
        [https://cloud.google.com/bigquery/pricing#on_demand_pricing](https://cloud.google.com/bigquery/pricing#on_demand_pricing)
      </td>
    </tr>

    <tr>
      <td>
        FinOps
      </td>

      <td>
        Transferred Billing Data
      </td>

      <td>
        Storage Bucket
      </td>

      <td>
        $0.02–$0.023 per GB per month.
      </td>

      <td>
        [https://cloud.google.com/storage/pricing#price-tables](https://cloud.google.com/storage/pricing#price-tables)
      </td>
    </tr>
  </tbody>
</Table>

> 📘 Note:
>
> These charges are based on the GCP pricing references. **Actual cost may vary** based on volume and consumption.
