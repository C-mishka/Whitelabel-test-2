---
title: Onboarding of Billing Account - Manual Approach (COPY)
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
  uri: Settings
---
## Overview

In this section, we'll help guide you in onboarding a Google Cloud Platform (GCP) Billing Account into Test Customer 1.

## Pre-onboarding

GCP Projects can be onboarded as a **Billing Account** in Test Customer 1. Onboarding a Billing Account allows you to discover the cost information of all its linked GCP Projects.

However, before your GCP project can be onboarded into Test Customer 1, there are certain prerequisites that need to be met.

### Set Up Cloud Billing Data Export to BigQuery:

To enable your Cloud Billing usage costs and/or pricing data to be exported to BigQuery, please do the following:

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

* In GCP, enable API Access for the Cloud Resource Manager API, Recommender API, Cloud Billing API, and Compute Engine API in the **API & Services – Library** screen.

> 📘 Automated Approach for GCP Billing Account Onboarding:
>
> * When it comes to onboarding Google Cloud Platform (GCP) billing accounts into Test Customer 1, one method that might be best for certain situations is to use the GCP cloud shell interface. Execute the below command to download the shell script in GCP CLI and run it to help in onboarding the GCP Billing Account.
> * wget [https://storage.googleapis.com/gcp-onboarding-script/Corestack-Onboarding/GCP-Billing%20Account.sh](https://storage.googleapis.com/gcp-onboarding-script/Corestack-Onboarding/GCP-Billing%20Account.sh)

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
2. Navigate to the *Storage - Browser* screen.
3. Click **Create bucket**. The *Create bucket* screen appears.
4. Provide a unique value in the *Name your bucket* field along with the other details required to create the bucket.
5. Click the **Create** button.
6. Copy the value provided in the *Name your bucket* field.

## Schedule Queries in GCP

Next, you need to schedule some queries in GCP. Navigate to the *Schedule Query Page* in the GCP console then follow the steps below:

1. Login to the GCP console.
2. Navigate to the GCP BigQuery console.
3. On the left menu, click **Schedule Queries**. The schedule queries list appears.

![](https://files.readme.io/66e4687-gcp_1.PNG "gcp 1.PNG")

4. Click **Create Schedule Queries** located at the top of the page.

![](https://files.readme.io/482a719-gcp2.PNG "gcp2.PNG")

5. Copy each schedule query (*Daily Schedule Query*, *Monthly Schedule Query*, and *On-demand Schedule Query*).
6. For the *Daily Schedule Query*, schedule it on an **hourly** basis. 

![](https://files.readme.io/b168a85-gcp3.PNG "gcp3.PNG")

7. For the *Monthly Schedule Query*, schedule it on the fifth of every month. 

![](https://files.readme.io/b6bad5a-gcp4.PNG "gcp4.PNG")

8. For *On-demand Schedule Query*, run it in real time. 

![](https://files.readme.io/4188734-gcp5.PNG "gcp5.PNG")

9. Select the **Data location** for the query to be executed.

<Image title="Picture 1.png" align="center" className="border" border={true} src="https://files.readme.io/204d326-Picture_1.png" />

> 📘 Note:
>
> The Data location selected should be the same as what was selected for **Bucket** and the **Dataset**.

![](https://files.readme.io/559773d-gcp6.PNG "gcp6.PNG")

> 🚧 Note:
>
> For the code snippets below, you need to insert your *table id* and *bucket name*.

### Daily Schedule Query

<HTMLBlock>{`
<style>
  .content-toc {
    display: none !important;
  }
  .content-body {
    max-width: none !important;
    width: 100% !important;
}
</style>
`}</HTMLBlock>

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
OPTIONS ( uri = CONCAT('gs://<your bucket name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '/', CAST(DATE(CURRENT_DATE()) as STRING FORMAT('YYYY-MM-DD')), '/*.csv'),
format='JSON',
overwrite=False) AS
SELECT
*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
`<complete table id>` as B
WHERE
B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM'))) AND B.cost != 0.0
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
OPTIONS ( uri = CONCAT('gs://<your bucket name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '_backfill/*.csv'),
format='JSON',
overwrite=True) AS
SELECT
*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
`<complete table id>` as B
WHERE
B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM')))
AND B.cost != 0.0
```

### On-Demand Scheduled Query

```sql On-demand Scheduled Query 1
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
OPTIONS ( uri = CONCAT('gs://<your bucket name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '/*.csv'),
format='JSON',
overwrite=True) AS
SELECT
*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
`<Your complete Table Id goes here>` as B
WHERE
B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM')))
AND B.cost != 0.0
```
```mysql On-demand Scheduled Query 2
DECLARE
unused STRING;
DECLARE
current_month_date DATE DEFAULT DATE_SUB(@run_date, INTERVAL 2 MONTH);
DECLARE
cost_data_invoice_month NUMERIC DEFAULT EXTRACT(MONTH
FROM
current_month_date);
DECLARE
cost_data_invoice_year NUMERIC DEFAULT EXTRACT(YEAR
FROM
current_month_date);
EXPORT DATA
OPTIONS ( uri = CONCAT('gs://<your bucket name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '/*.csv'),
format='JSON',
overwrite=True) AS
SELECT
*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
`<your Complete Table id goes here>` as B
WHERE
B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM')))
AND B.cost != 0.0
```
```mysql On-demand Scheduled Query 3
DECLARE
unused STRING;
DECLARE
current_month_date DATE DEFAULT DATE_SUB(@run_date, INTERVAL 3 MONTH);
DECLARE
cost_data_invoice_month NUMERIC DEFAULT EXTRACT(MONTH
FROM
current_month_date);
DECLARE
cost_data_invoice_year NUMERIC DEFAULT EXTRACT(YEAR
FROM
current_month_date);
EXPORT DATA
OPTIONS ( uri = CONCAT('gs://<your bucket name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '/*.csv'),
format='JSON',
overwrite=True) AS
SELECT
*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
`Your complete Table Id goes here` as B
WHERE
B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM')))
AND B.cost != 0.0
```

## Retrieving Onboarding Information from the GCP Console

Based on the authentication protocol being used in Test Customer 1 (refer to the options below for guidance), certain information must be retrieved from the GCP console.

### Service Account protocol:

A service account must be created in your GCP Project. Then, you need to create a service account key and download it as a JSON file. Also, the *Project ID* must be retrieved from your GCP Project.

#### How to Download the Credentials File (JSON):

1. Navigate to the *Credentials* screen.
2. Click **Create credentials** and select **Service account**. The *Create service account* page appears.
3. Provide the necessary details to create a service account: *Name*, *ID*, and *Description*.
4. Click the **Create** button.
5. Click **Select a role** to select the required roles.
6. Click the **Continue** button.
7. Click **Create key**.
8. Select **JSON** as the *Key type*.
9. Click the **Create** button. A JSON key file will be downloaded.
10. Click **Done**.

#### Project ID:

Refer to the steps in the [*Project ID*](#project-id) topic of the *OAuth2 Based* section above. 

Provide the JSON and *Project ID* while onboarding the GCP Project in Test Customer 1 when using the *Service Account* option.

### OAuth2 protocol:

The following values must be generated/copied from your GCP Project and configured in Test Customer 1.

#### Client ID & Client Secret:

1. Login to the GCP console.
2. Navigate to the *Credentials* screen.
3. Click **Create credentials** and select **OAuth client ID**.
4. Select **Web application** in the *Application type* field.
5. Specify the following URI in the *Authorized redirect URIs* by clicking the **Add URI** button: 

```text URI
https://corestack.io/
```

6. Click the **Create** button. The **Client ID** and **Client secret** values will be displayed.

#### Scope:

The OAuth 2.0 scope information for a GCP project can be found at: [https://www.googleapis.com/auth/cloud-platform](https://www.googleapis.com/auth/cloud-platform).

#### Project ID:

The project ID is a unique identifier for a project and is used only within the GCP console.

1. Navigate to the *Projects* screen in the GCP console.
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

Copy these details and provide them while onboarding your GCP Project into Test Customer 1 when using the **OAuth2** option.

## Onboarding your GCP Billing Account

The following steps need to be performed to onboard a GCP Billing Account into Test Customer 1:

1. Click the **Add New** button in the Test Customer 1 dashboard and select **Single Account**.
2. Click **Start Now**.
3. Select the **GCP** option in the *Public Cloud* field.
4. Click the **Get Started** button.
5. Select the required option in the *Access Type* field. The options are: **Assessment** and **Assessment + Governance**.
6. Select the **Billing Account** option in the *Account Type* field.
7. Select the required option in the *Authentication Protocol* field. The options are: **OAuth2** and **Service Account**.
8. Click **Next**.
9. Provide the necessary details explained in the *Pre-onboarding* section above based on the option selected in the *Authentication Protocol* field (*Client ID, Client Secret, Scope, Project ID, Redirect URI, Authorization Code, Bucket Name, Billing Account ID,* and *Dataset ID* **OR** *Bucket Name, Billing Account ID, Dataset ID, Project ID,* and *Credentials File (JSON)*).
10. Click the **Validate** button.
11. The **Advanced Settings** section will be displayed with additional fields (*Name* and *Scope*).
12. Modify the pre-populated name of the account in the *Name* field, if required.
13. Select the required option in the *Scope* field. The options are: **Account, Private,** and **Tenant**.
14. Click the **I'm Done** button.

### Additional Values from the Parent Billing Account:

In addition to the authentication protocol prerequisites explained previously, there are a few additional values that must be generated/copied from your parent GCP billing account and configured in Test Customer 1.

#### Parent Billing Account ID:

1. Login to the GCP console.
2. Navigate to the *Manage Billing Accounts* screen.
3. Click **My Projects**. The list of projects will be displayed.
4. Copy the **Billing Account ID** for the required projects.

Provide these details in Test Customer 1 for your Billing Account onboarding, along with either the *OAuth2* or *Service Account* information explained above based on your *Authentication Protocol* selection.

### On-demand Scheduled Query

```sql On-demand Scheduled Query 1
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
OPTIONS ( uri = CONCAT('gs://<your bucket name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '/*.csv'),
format='JSON',
overwrite=True) AS
SELECT
*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
`<Your complete Table Id goes here>` as B
WHERE
B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM')))
AND B.cost != 0.0
```
```mysql On-demand Scheduled Query 2
DECLARE
unused STRING;
DECLARE
current_month_date DATE DEFAULT DATE_SUB(@run_date, INTERVAL 2 MONTH);
DECLARE
cost_data_invoice_month NUMERIC DEFAULT EXTRACT(MONTH
FROM
current_month_date);
DECLARE
cost_data_invoice_year NUMERIC DEFAULT EXTRACT(YEAR
FROM
current_month_date);
EXPORT DATA
OPTIONS ( uri = CONCAT('gs://<your bucket name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '/*.csv'),
format='JSON',
overwrite=True) AS
SELECT
*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
`<your Complete Table id goes here>` as B
WHERE
B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM')))
AND B.cost != 0.0
```
```mysql On-demand Scheduled Query 3
DECLARE
unused STRING;
DECLARE
current_month_date DATE DEFAULT DATE_SUB(@run_date, INTERVAL 3 MONTH);
DECLARE
cost_data_invoice_month NUMERIC DEFAULT EXTRACT(MONTH
FROM
current_month_date);
DECLARE
cost_data_invoice_year NUMERIC DEFAULT EXTRACT(YEAR
FROM
current_month_date);
EXPORT DATA
OPTIONS ( uri = CONCAT('gs://<your bucket name>/', CAST(cost_data_invoice_year AS STRING), '-', CAST(current_month_date AS STRING FORMAT('MM')), '/*.csv'),
format='JSON',
overwrite=True) AS
SELECT
*, (SELECT STRING_AGG(display_name, '/') FROM B.project.ancestors) organization_list
FROM
`Your complete Table Id goes here` as B
WHERE
B.invoice.month = CONCAT(CAST(cost_data_invoice_year AS STRING), CAST(current_month_date AS STRING FORMAT('MM')))
AND B.cost != 0.0
```