---
title: Pre-Onboarding for GCP Parent Billing Accounts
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
      slug: how-to-onboard-a-gcp-parent-billing-account
      title: How to Onboard a GCP Parent Billing Account
category:
  uri: Settings
---
# Introduction

This user guide will explain how to perform the pre-onboarding steps required for onboarding a GCP Parent Billing Account into Test Customer 1.

# Pre-onboarding

GCP Projects can be onboarded as a parent billing account. Onboarding a parent billing account allows you to discover the cost information for a parent account and all linked GCP Projects.

However, before your GCP project can be onboarded into the platform there are certain prerequisites that need to be set up.

## GCP Project Permissions

The following permissions must be configured in your GCP Project before onboarding.

### API access:

* Enable API Access for Cloud Resource Manager API, Cloud Billing API, Security Command Center API in the _API & Services – Library_ screen.

### User account permissions:

A user account must be created with the following permissions:

```
<UL style="list-style-type:circle;">
  <li><b>For Assessment:</b> Project Viewer (Read only).</li>
  <li><b>For Assessment + Governance:</b> Project Editor (View and Modify).</li>
  <li><b>Security Command Center Access:</b> Either Security Center Admin or Security Center Admin Viewer role is required for security vulnerability and compliance.</li>
  <li><b>Operations Governance:</b> Logging Admin & Pub/Sub Admin.</li>
</UL>
```

### Service account permissions:

A service account must be created with the following permissions:

```
<UL style="list-style-type:circle;">
  <li><b>For Assessment:</b> Project Viewer (Read only).</li>
  <li><b>For Assessment + Governance:</b> Project Editor (View and Modify).</li>
  <li><b>Security Command Center Access:</b> Either Security Center Admin or Security Center Admin Viewer role is required for security vulnerability and compliance.</li>
  <li><b>Operations Governance:</b> Logging Admin & Pub/Sub Admin.</li>
</UL>
```

## Parent Billing Account Prerequisites:

* Schedule queries in the GCP BigQuery console.
* Create a **Bucket** for BigQuery data transfer (under the same GCP Project where BigQuery exists).

<Callout icon="📘" theme="info">
  **NOTE**: If threats and advanced security health analytic policies are required then the **Security Command Center premium tier** needs to be enabled.
</Callout>

## Retrieve Onboarding Information from the GCP Console

Based on the authentication protocol being used in the platform (refer to the options below for guidance), certain information must be retrieved from the GCP console.

### OAuth2 Protocol:

The following values must be generated/copied from your GCP Project and configured in the platform:

#### Client ID & Client Secret:

1. Login to the GCP console.
2. Navigate to the _Credentials_ screen.
3. Click **Create credentials** and select **OAuth client ID**.
4. Select **Web application** in the _Application type_ field.
5. Specify the following URI in the _Authorized redirect URIs_ field by clicking the **Add URI** button:

```text URI
https://corestack.io/
```

6. Click the**Create** button. The **Client ID** and **Client Secret** values will be displayed.

#### Scope:

The OAuth 2.0 scope information for a GCP project can be found here: [https://www.googleapis.com/auth/cloud-platform](https://www.googleapis.com/auth/cloud-platform).

#### Project ID:

The project ID is a unique identifier for a project and is used only within the console.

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

```text Constructed URL
https://accounts.google.com/o/oauth2/auth?response_type=code&client_id=<Client ID>&redirect_uri=<Redirect URI>&scope=https://www.googleapis.com/auth/cloud-platform&prompt=consent&access_type=offline
```

2. Open a browser window in private mode (e.g. InPrivate, Incognito) and use it to access the above URL.
3. Login using your GCP credentials.
4. The page will be redirected to the Redirect URI, but the address bar will have the **Authorization Code** specified after `code=`.

> 📘 Note:
>
> The values retrieved in the earlier steps can be used instead of `<Client ID>` and `<Redirect URI>` specified in the URL format.

Copy these details and provide them while onboarding your GCP Project into the platform when using the _OAuth2_ protocol option.

### Service Account Protocol:

A service account must be created in your GCP Project. Then, you need to create a service account key and download it as a JSON file. Also, the _Project ID_ must be retrieved from your GCP Project.

#### How to Download the Credentials File (JSON):

1. Navigate to the _Credentials_ screen.
2. Click **Create credentials** and select **Service account**. The _Create service account_ page appears.
3. Provide the necessary details to create a service account: _Name_, _ID_, _Description_.
4. Click the **Create** button.
5. Click **Select a role** to select the required roles.
6. Click the **Continue** button.
7. Click **Create key**.
8. Select **JSON** as the _Key type_.
9. Click the **Create** button. A JSON key file will be downloaded.
10. Click **Done**.

#### Project ID:

Refer to the steps in the [_Project ID_](#project-id) topic in the previous _OAuth2 Based_ section.

Provide the JSON and _Project ID_ while onboarding the GCP Project in the platform when using the _Service Account_ protocol option.

### Additional Values from the Parent Billing Account:

In addition to the prerequisites explained earlier, there are a few additional values that must be generated/copied from your GCP Parent Billing Account and configured in the platform.

#### Bucket Name:

1. Login to the GCP console.
2. Navigate to the _Storage - Browser_ screen.
3. Click **Create bucket**. The _Create bucket_ screen appears.
4. Provide a unique value in the _Name your bucket_ field along with the other details required to create the bucket.
5. Click the **Create** button.
6. Copy the value provided in the _Name your bucket_ field.

#### Billing Account ID:

1. Login to the GCP console.
2. Navigate to the _Manage Billing Accounts_ screen.
3. Click **My Projects**. A list of projects will be displayed.
4. Copy the **Billing Account ID** for the required projects.

#### Set Up Cloud Billing Data Export to BigQuery:

To enable Cloud Billing data export to BigQuery, refer to the [GCP configuration guide](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-setup).

Provide these details in the platform for your Parent Billing Account onboarding, along with either the _OAuth2_ or _Service Account_ information explained above, based on your _Authentication Protocol_ selection.

## Schedule Queries in GCP

Navigate to the _Schedule Query Page_ in GCP, then follow the below steps:

1. Login to the GCP console.
2. Navigate to the **GCP BigQuery console**.
3. On the left menu, click **Schedule Queries**. The schedule queries list appears.

![](https://files.readme.io/abc9520-gcp_1.PNG "gcp 1.PNG")

4. Click **Create Schedule Queries** located at the top of the page.

![](https://files.readme.io/5cfaf02-gcp2.PNG "gcp2.PNG")

5. Copy each schedule query (_Daily Schedule Query_, _Monthly Schedule Query_ and _On-demand Schedule Query_).
6. For the _Daily Schedule Query_, schedule it on an hourly basis.

![](https://files.readme.io/98fa435-gcp3.PNG "gcp3.PNG")

7. For the _Monthly Schedule Query_, schedule it on the fifth of every month.

![](https://files.readme.io/17de10a-gcp4.PNG "gcp4.PNG")

8. For the _On-demand Schedule Query_, run the query in real time.

![](https://files.readme.io/0acc4cb-gcp5.PNG "gcp5.PNG")

![](https://files.readme.io/4aac0af-gcp6.PNG "gcp6.PNG")

> 🚧 Note:
>
> You need to insert your own _dataset id_ and _bucket name_ into the code snippets below.

### Daily Schedule Query

```sql Daily Schedule Query
DECLARE
  unused STRING;
DECLARE
  current_month_date DATE DEFAULT DATE_SUB(@run_date, INTERVAL 0 MONTH);
DECLARE
  cost_data_invoice_month NUMERIC DEFAULT EXTRACT(MONTH
  FROM
    current_month_date);
DECLARE
  cost_data_invoice_year NUMERIC DEFAULT EXTRACT(YEAR
  FROM
    current_month_date);
EXPORT DATA
  OPTIONS ( uri = CONCAT('gs://<your_bucket_name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '/*.csv'),
    format='JSON',
    overwrite=True) AS
SELECT
  *, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
  `<Your Complete Data setDataset ID>` as B
WHERE
  B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM')))
  AND B.cost != 0.0
```

### Monthly Schedule Query

```sql Monthly Schedule Query
DECLARE
  unused STRING;
DECLARE
  current_month_date DATE DEFAULT DATE_SUB(@run_date, INTERVAL 1 MONTH);
DECLARE
  cost_data_invoice_month NUMERIC DEFAULT EXTRACT(MONTH
  FROM
    current_month_date);
DECLARE
  cost_data_invoice_year NUMERIC DEFAULT EXTRACT(YEAR
  FROM
    current_month_date);
EXPORT DATA
  OPTIONS ( uri = CONCAT('gs://<your_bucket_name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '/*.csv'),
    format='JSON',
    overwrite=True) AS
SELECT
  *, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
  `<Your Complete Data setDataset ID>` as B
WHERE
  B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM')))
  AND B.cost != 0.0
```

### On-demand Schedule Query

```sql On-demand Schedule Query
DECLARE
  unused STRING;
DECLARE
  current_month_date DATE DEFAULT DATE_SUB(@run_date, INTERVAL <Change the Period> MONTH);
DECLARE
  cost_data_invoice_month NUMERIC DEFAULT EXTRACT(MONTH
  FROM
    current_month_date);
DECLARE
  cost_data_invoice_year NUMERIC DEFAULT EXTRACT(YEAR
  FROM
    current_month_date);
EXPORT DATA
  OPTIONS ( uri = CONCAT('gs://<your_bucket_name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '/*.csv'),
    format='JSON',
    overwrite=True) AS
SELECT
  *, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
  `<Your Complete Data setDataset ID>` as B
WHERE
  B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM')))
  AND B.cost != 0.0
```

> 🚧 Note:
>
> In the _Period_ column, you need to update the interval range from **1** to **3** and create a schedule 3 times.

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
