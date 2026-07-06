---
title: Pre-Onboarding for GCP Billing Accounts
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: how-to-onboard-a-gcp-billing-account-2
      title: How to Onboard a GCP Billing Account
category:
  uri: Settings
---
# Introduction

This user guide will explain how to perform the pre-onboarding steps required for onboarding a GCP Cloud Billing Account into Test Customer 1.

# Pre-onboarding

GCP Projects can be onboarded as a **Billing Account** in the platform. Onboarding a Billing Account allows you to discover the cost information of all its linked GCP Projects.

However, before your GCP project can be onboarded into the platform, there are certain prerequisites that need to be met.

## Set Up Cloud Billing Data Export to BigQuery:

To allow your Cloud Billing usage costs and/or pricing data to be exported to BigQuery, please do the following:

1. in the Google Cloud console, go to the **[Billing export page](https://console.cloud.google.com/billing/export)**.
2. Click to select the cloud **Billing account** for which you would like to export the billing data. The Billing export page opens for the selected billing account.
3. On the **BigQuery export** tab, click **Edit settings** for each type of data you'd like to export. Each type of data is configured separately.
4. From the **Projects** list, select the [project that you set up](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-setup#project) which will contain your [BigQuery dataset](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-setup#create-bq-dataset).

   The project you select is used to store the exported Cloud Billing data in the BigQuery dataset.

   * For standard and detailed usage cost data exports, the Cloud Billing data includes usage/cost data for all [Cloud projects paid for by the same Cloud Billing account](https://cloud.google.com/billing/docs/how-to/view-linked).
   * For pricing data export, the Cloud Billing data includes only the pricing data specific to the [Cloud Billing account that is linked to the selected dataset project](https://cloud.google.com/billing/docs/how-to/view-linked).
5. From the **Dataset ID** field, select the [dataset that you set up](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-setup#create-bq-dataset) which will contain your exported Cloud Billing data.

   For all types of Cloud Billing data exported to BigQuery, the following applies:

   * The BigQuery API is required to export data to BigQuery. If the project you selected doesn't have the BigQuery API enabled, you will be prompted to enable it. Click **Enable BigQuery API** to enable the API.
   * If the project you selected doesn't contain any BigQuery datasets, you will be prompted to create one. If necessary, [follow these steps to create a new dataset](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-setup#create-bq-dataset).
   * If you use an existing dataset, review the [limitations](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-setup#limitations) that might impact exporting your billing data to BigQuery, such as being unable to export data to datasets configured to use customer-managed key encryption.

     For pricing data export, the BigQuery Data Transfer Service API is required to export the data to BigQuery. If the project you selected doesn't have the BigQuery Data Transfer Service API enabled, you are prompted to enable it. If necessary, [follow these steps to enable the API](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-setup#api).
6. Click **Save**.

## GCP Project Permissions

The following permissions must be configured in your GCP Project before onboarding.

### User Account Permissions:

<ul>
  <li>A user account must be created in GCP with the following permissions:</li>

  <ul style={{listStyleType: "circle"}}>
    <li> <b> Project Editor </b> (View and Modify.)</li>

    <li><b> Billing Account Admin </b> (This is required for exporting the billing data to a BigQuery dataset. If the data is already exported, then this permission is not required.)</li>
    <li><b> BigQuery Admin </b> (If the BigQuery dataset exported is in a different project, you need this access to retrieve the BigQuery dataset name. )</li>
  </ul>
</ul>

### API Access:

The following APIs must be enabled in GCP is they are not already:

* **Compute.googleapis.com**
* **Cloudresourcemanager.googleapis.com**
* **Cloudbilling.googleapis.com**
* **Recommender.googleapis.com**
* **Billingbudgets.googleapis.com**

### Steps for enabling the APIs:

1. **Open the API Library:** Sign in to the GCP Console, then navigate to **APIs & Services > Library.**

<Image align="center" border={true} src="https://files.readme.io/0c651a12467d269586fcef01b65f519ca2b2cca4d533b3d067eefe05e84719bb-image.png" className="border" />

2. **Search for Each API:**

<Image align="center" border={true} src="https://files.readme.io/3c6f172692a92e5d6748c46e9bd4860b94ea0159d6d34c8ff0cd13c3ad79e68a-image.png" className="border" />

**Compute Engine API:** Search for “Compute Engine API” (corresponds to compute.googleapis.com).

![](https://files.readme.io/d321981c8d3df73a9bead6997ec3f50f8165fa9b61e7bc026b68c56a696220f7-image.png)

**Cloud Resource Manager API:** Search for “Cloud Resource Manager API” (corresponds to cloudresourcemanager.googleapis.com).

![](https://files.readme.io/62f793a04b26c14f88c42eba1b8501b154c8bbcd7023c0ed0f420484be079e9a-image.png)

**Cloud Billing API:** Search for “Cloud Billing API” (corresponds to cloudbilling.googleapis.com).

![](https://files.readme.io/a53bf03f99a52aeaf0ae3402771502fc0779b6937d57c42bfec6d1c5e0216f84-image.png)

**Recommender API:** Search for “Recommender API” (corresponds to recommender.googleapis.com).

![](https://files.readme.io/afaa8168c513d82c10c02a1398f55b8fe287d5465137268edd448b997960dc51-image.png)

**Cloud Billing Budget API:** Search for "Cloud Billing Budget API" (corresponds to billingbudgets.googleapis.com)

<Image align="right" src="https://files.readme.io/75a0dd0354f02af5b4b8d5e9a11ae42c448584122b849ec210f6571e1d8460c9-image.png" />

**Service Usage API:** Search for "Service Usage API" (corresponds to serviceusage.googleapis.com)

![](https://files.readme.io/92892930b22cb658bd54b0b06376241cc13e14bbcedfdf5c1bcca61e49713fcb-image.png)

**Enable Each API:** Click on each API in the search results and click the **Enable** button.

<Image align="center" border={true} src="https://files.readme.io/d553c4b35230e966d8a868e16291892a7c6cbda83f1bcd8a695b79e432eaad1e-image.png" className="border" />

### Service Account Permissions:

<ul>
  <li>A service account must be created in GCP with the following permissions:</li>

  <ul style={{listStyleType: "circle"}}>
    <li>Project Viewer (Read only).</li>
  </ul>
</ul>

#### Billing Account Prerequisites:

* Schedule queries must be created in the GCP BigQuery console.
* Create a **Bucket** for a BigQuery data transfer (under the same GCP Project where BigQuery exists).

> 📘 Note:
>
> The **Bucket, Dataset** and **Scheduled Query** created should be in the same location for the schedule query to execute successfully.

#### Bucket Name:

1. Login to the GCP console.
2. Navigate to the _Storage - Browser_ screen.
3. Click **Create bucket**. The _Create bucket_ screen appears.
4. Provide a unique value in the _Name your bucket_ field along with the other details required to create the bucket.
5. Click the **Create** button.
6. Copy the value provided in the _Name your bucket_ field.

## Schedule Queries in GCP

Next, you need to schedule some queries in GCP. Navigate to the _Schedule Query Page_ in the GCP console then follow the steps below:

1. Login to the GCP console.
2. Navigate to the GCP BigQuery console.
3. On the left menu, click **Schedule Queries**. The schedule queries list appears.

![](https://files.readme.io/66e4687-gcp_1.PNG "gcp 1.PNG")

4. Click **Create Schedule Queries** located at the top of the page.

![](https://files.readme.io/482a719-gcp2.PNG "gcp2.PNG")

5. Copy each schedule query (_Daily Schedule Query_, _Monthly Schedule Query_, and _On-demand Schedule Query_).
6. For the _Daily Schedule Query_, schedule it on an **hourly** basis.

![](https://files.readme.io/b168a85-gcp3.PNG "gcp3.PNG")

7. For the _Monthly Schedule Query_, schedule it on the fifth of every month.

![](https://files.readme.io/b6bad5a-gcp4.PNG "gcp4.PNG")

8. For _On-demand Schedule Query_, run it in real time.

![](https://files.readme.io/4188734-gcp5.PNG "gcp5.PNG")

9. Select the **Data location** for the query to be executed.

<Image align="center" border={true} src="https://files.readme.io/204d326-Picture_1.png" title="Picture 1.png" className="border" />

> 📘 Note:
>
> The Data location selected should be the same as what was selected for **Bucket** and the **Dataset**.

![](https://files.readme.io/559773d-gcp6.PNG "gcp6.PNG")

> 🚧 Note:
>
> For the code snippets below, you need to insert your _table id_ and _bucket name_.

### Daily Schedule Query

```sql Daily Schedule Query
DECLARE bucket_name STRING DEFAULT '<your bucket name>';  
DECLARE current_date DATE DEFAULT CURRENT_DATE; 

-- Daily  

DECLARE start_date TIMESTAMP DEFAULT TIMESTAMP(DATE_TRUNC(current_date, MONTH), 'US/Pacific');  
DECLARE end_date TIMESTAMP DEFAULT TIMESTAMP(DATE_TRUNC(DATE_ADD(current_date, INTERVAL 1 MONTH), MONTH), 'US/Pacific');  
DECLARE bucket_path STRING DEFAULT CONCAT('gs://', bucket_name, '/', FORMAT_DATE('%G-%m', current_date), '/', FORMAT_DATE('%F', current_date), '/*.csv'); 
EXPORT DATA OPTIONS (uri=(bucket_path), format='JSON', overwrite=True) AS 
SELECT
*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list 
FROM `<complete table id>` as B 
WHERE usage_start_time >= start_date AND usage_start_time < end_date AND _PARTITIONTIME >= TIMESTAMP(EXTRACT(DATE FROM start_date)) ; 
```

### Monthly Schedule Query

```sql Monthly Schedule Query
DECLARE bucket_name STRING DEFAULT '<your bucket name>';  
DECLARE current_date DATE DEFAULT CURRENT_DATE; 

--Backfill 

DECLARE start_date TIMESTAMP DEFAULT TIMESTAMP(DATE_TRUNC(DATE_SUB(current_date, INTERVAL 1 MONTH), MONTH), 'US/Pacific');  
DECLARE end_date TIMESTAMP DEFAULT TIMESTAMP(DATE_TRUNC(DATE_ADD(EXTRACT(DATE FROM start_date), INTERVAL 1 MONTH), MONTH), 'US/Pacific');  
DECLARE bucket_path STRING DEFAULT CONCAT('gs://', bucket_name, '/', FORMAT_TIMESTAMP('%G-%m', start_date), '_backfill/*.csv'); 
EXPORT DATA OPTIONS (uri=(bucket_path), format='JSON', overwrite=True) AS 
SELECT  

*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list 

FROM `<complete table id>` as B 
WHERE usage_start_time >= start_date AND usage_start_time < end_date AND _PARTITIONTIME >= TIMESTAMP(EXTRACT(DATE FROM start_date)) ; 
```

### On-Demand Scheduled Query

```sql On-demand Scheduled Query 1
DECLARE bucket_name STRING DEFAULT '<your bucket name>';  
DECLARE current_date DATE DEFAULT CURRENT_DATE; 

--Backfill 

DECLARE start_date TIMESTAMP DEFAULT TIMESTAMP(DATE_TRUNC(DATE_SUB(current_date, INTERVAL 1 MONTH), MONTH), 'US/Pacific');  
DECLARE end_date TIMESTAMP DEFAULT TIMESTAMP(DATE_TRUNC(DATE_ADD(EXTRACT(DATE FROM start_date), INTERVAL 1 MONTH), MONTH), 'US/Pacific');  
DECLARE bucket_path STRING DEFAULT CONCAT('gs://', bucket_name, '/', FORMAT_TIMESTAMP('%G-%m', start_date), '_backfill/*.csv'); 
EXPORT DATA OPTIONS (uri=(bucket_path), format='JSON', overwrite=True) AS 
SELECT  

*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list 

FROM `<complete table id>` as B 
WHERE usage_start_time >= start_date AND usage_start_time < end_date AND _PARTITIONTIME >= TIMESTAMP(EXTRACT(DATE FROM start_date)) ; 
```
```mysql On-demand Scheduled Query 2
DECLARE bucket_name STRING DEFAULT '<your bucket name>';  
DECLARE current_date DATE DEFAULT CURRENT_DATE; 

--Backfill 

DECLARE start_date TIMESTAMP DEFAULT TIMESTAMP(DATE_TRUNC(DATE_SUB(current_date, INTERVAL 2 MONTH), MONTH), 'US/Pacific');  
DECLARE end_date TIMESTAMP DEFAULT TIMESTAMP(DATE_TRUNC(DATE_ADD(EXTRACT(DATE FROM start_date), INTERVAL 1 MONTH), MONTH), 'US/Pacific');  
DECLARE bucket_path STRING DEFAULT CONCAT('gs://', bucket_name, '/', FORMAT_TIMESTAMP('%G-%m', start_date), '_backfill/*.csv'); 
EXPORT DATA OPTIONS (uri=(bucket_path), format='JSON', overwrite=True) AS 
SELECT  

*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list 

FROM `<complete table id>` as B 
WHERE usage_start_time >= start_date AND usage_start_time < end_date AND _PARTITIONTIME >= TIMESTAMP(EXTRACT(DATE FROM start_date)) ; 
```
```mysql On-demand Scheduled Query 3
DECLARE bucket_name STRING DEFAULT '<your bucket name>';  
DECLARE current_date DATE DEFAULT CURRENT_DATE; 

--Backfill 

DECLARE start_date TIMESTAMP DEFAULT TIMESTAMP(DATE_TRUNC(DATE_SUB(current_date, INTERVAL 3 MONTH), MONTH), 'US/Pacific');  
DECLARE end_date TIMESTAMP DEFAULT TIMESTAMP(DATE_TRUNC(DATE_ADD(EXTRACT(DATE FROM start_date), INTERVAL 1 MONTH), MONTH), 'US/Pacific');  
DECLARE bucket_path STRING DEFAULT CONCAT('gs://', bucket_name, '/', FORMAT_TIMESTAMP('%G-%m', start_date), '_backfill/*.csv'); 
EXPORT DATA OPTIONS (uri=(bucket_path), format='JSON', overwrite=True) AS 
SELECT  

*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list 

FROM `<complete table id>` as B 
WHERE usage_start_time >= start_date AND usage_start_time < end_date AND _PARTITIONTIME >= TIMESTAMP(EXTRACT(DATE FROM start_date)) ; 
```

## Retrieving Onboarding Information from the GCP Console

Based on the authentication protocol being used in the platform (refer to the options below for guidance), certain information must be retrieved from the GCP console.

### Service Account protocol:

A service account must be created in your GCP Project. Then, you need to create a service account key and download it as a JSON file. Also, the _Project ID_ must be retrieved from your GCP Project.

#### How to Download the Credentials File (JSON):

1. Navigate to the _Credentials_ screen.
2. Click **Create credentials** and select **Service account**. The _Create service account_ page appears.
3. Provide the necessary details to create a service account: _Name_, _ID_, and _Description_.
4. Click the **Create** button.
5. Click **Select a role** to select the required roles.
6. Click the **Continue** button.
7. Click **Create key**.
8. Select **JSON** as the _Key type_.
9. Click the **Create** button. A JSON key file will be downloaded.
10. Click **Done**.

#### Project ID:

Refer to the steps in the [_Project ID_](#project-id) topic of the _OAuth2 Based_ section above.

Provide the JSON and _Project ID_ while onboarding the GCP Project in the platform when using the _Service Account_ option.

### OAuth2 protocol:

The following values must be generated/copied from your GCP Project and configured in the platform.

#### Client ID & Client Secret:

1. Login to the GCP console.
2. Navigate to the _Credentials_ screen.
3. Click **Create credentials** and select **OAuth client ID**.
4. Select **Web application** in the _Application type_ field.
5. Specify the following URI in the _Authorized redirect URIs_ by clicking the **Add URI** button:

```text URI
https://corestack.io/
```

6. Click the **Create** button. The **Client ID** and **Client secret** values will be displayed.

#### Scope:

The OAuth 2.0 scope information for a GCP project can be found at: [https://www.googleapis.com/auth/cloud-platform](https://www.googleapis.com/auth/cloud-platform).

#### Project ID:

The project ID is a unique identifier for a project and is used only within the GCP console.

1. Navigate to the _Projects_ screen in the GCP console.
2. The **Project ID** will be displayed next to your GCP project in the project list.

#### Redirect URI:

The following redirect URI that is configured while creating the Client ID and Client Secret must be used:

```text Redirect URI
https://corestack.io/
```

#### Authorization Code:

The authorization code must be generated with user consent and required permissions.

1. Construct a URL in the following format:

```text Contructed URL
https://accounts.google.com/o/oauth2/auth?response_type=code&client_id=<Client ID>&redirect_uri=<Redirect URI>&scope=https://www.googleapis.com/auth/cloud-platform&prompt=consent&access_type=offline
```

2. Open a browser window in private mode (e.g. InPrivate, Incognito) and use it to access the above URL.
3. Login using your GCP credentials.
4. The page will be redirected to the **Redirect URI**, but the address bar will have the **Authorization Code** specified after `code=`.

> 📘 Note:
>
> The values retrieved in the earlier steps can be used instead of `<Client ID>` and `<Redirect URI>` specified in the URL format.

Copy these details and provide them while onboarding your GCP Project into the platform when using the **OAuth2** option.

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
        * *Throughput cost:** Free up to 10 GB for a billing account and $40 per TB beyond that.
        * *Storage cost:** $0.27 per GB per month.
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
        * *Alert Policies: **Free of charge.&#xA;**Monitoring:**  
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
        * *Storage cost for dataset:** $0.02 per GB (First 10 GB is free per month).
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
