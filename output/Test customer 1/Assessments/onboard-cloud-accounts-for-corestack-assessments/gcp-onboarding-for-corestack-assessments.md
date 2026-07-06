---
title: GCP Onboarding for Assessments
excerpt: >-
  Learn how to onboard your GCP cloud accounts to be compatible with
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

Once you've finished configuring all the necessary prerequisites in your GCP environment, you're ready to onboard your GCP cloud account(s) into the platform.

Onboarding in done from within the platform. While the specific onboarding steps may differ slightly depending on which type of cloud account(s) you want to onboard, in general the process is the same for GCP cloud accounts. 

In this user guide, we'll walk you through the onboarding steps for different GCP cloud account types and explain what specific actions must be taken in order to properly enable Assessments.

> 🚧 Before you start:
>
> If you haven't yet completed the required prerequisite configurations in your GCP cloud environment, please refer to our [GCP Prerequisites for Assessments](doc:gcp-prerequisites-for-corestack-assessments) user guide, complete the necessary steps, then return to this user guide.

# Onboard a GCP Billing Account

The following steps need to be performed to onboard a **GCP Billing Account** into the platform:

1. Click the **Add New** button in the *Account Governance* dashboard and select **Single Account**.
2. Click **Start Now**.

<Image align="center" className="border" border={true} src="https://files.readme.io/13e9976-c11.png" />

3. Select the **GCP** option in the *Public Cloud* field.
4. Click the **Get Started** button.

<Image align="center" className="border" border={true} src="https://files.readme.io/9a1c9ac-c12.png" />

5. Under *Access type*, you can select **Assessment** or **Assessment + Governance**. We recommend selecting *Assessment* since it will allow you to run Test Customer 1 Assessments while only providing Test Customer 1 with the minimum levels of access. Selecting *Assessment + Governance* will provide the same experience and functionality as *Assessment*. 

> 🚧 Note:
>
> As of **August 2023** the above statement is true -- however, in future updates there will be notable differences between the *Assessment* and *Assessment + Governance* options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

6. Select the **Billing Account** option in the *Account Type* field.

<Image align="center" className="border" border={true} src="https://files.readme.io/3a6db5d-c13.png" />

7. Select the required option in the *Authentication Protocol* field. The options are: **OAuth2** and **Service Account**.
8. Click **Next**.
9. Provide the necessary details explained in the *Pre-onboarding* section above based on the option selected in the *Authentication Protocol* field (*Client ID, Client Secret, Scope, Project ID, Redirect URI, Authorization Code, Bucket Name, Billing Account ID,* and *Dataset ID* **OR** *Bucket Name, Billing Account ID, Dataset ID, Project ID,* and *Credentials File (JSON)*).
10. Click the **Validate** button.

<Image align="center" className="border" border={true} src="https://files.readme.io/30d649f-c15.png" />

11. The **Advanced Settings** section will be displayed with additional fields (*Name* and *Scope*).
12. Modify the pre-populated name of the account in the *Name* field, if required.
13. Select the required option in the *Scope* field. The options are: **Account, Private,** and **Tenant**.
14. Click the **I'm Done** button.

<Image align="center" className="border" border={true} src="https://files.readme.io/ad507a6-c16.png" />

## Additional Values from the Parent Billing Account:

In addition to the authentication protocol prerequisites explained previously, there are a few additional values that must be generated/copied from your parent GCP billing account and configured in Test Customer 1.

### Parent Billing Account ID:

1. Login to the GCP console.
2. Navigate to the *Manage Billing Accounts* screen.
3. Click **My Projects**. The list of projects will be displayed.
4. Copy the **Billing Account ID** for the required projects.

Provide these details in Test Customer 1 for your Billing Account onboarding, along with either the *OAuth2* or *Service Account* information explained above based on your *Authentication Protocol* selection.

## On-demand Scheduled Query

```Text On-demand Scheduled Query 1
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
```Text On-demand Scheduled Query 2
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
```Text On-demand Scheduled Query 3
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

# Onboard a GCP Parent Billing Account

The following steps need to be performed in Test Customer 1 to onboard a **GCP Parent Billing Account**.

1. Navigate to the **Account Governance** page from the left menu. Click the **Add New** button in the top right and select **Single Account**.

![](https://files.readme.io/d8522c1-gp1.PNG "gp1.PNG")

2. Click **Start Now**.
3. Select the **GCP** option in the *Public Cloud* field.
4. Click the **Get Started** button.

![](https://files.readme.io/3a6d8dc-gp2.PNG "gp2.PNG")

5. Under *Access type*, you can select **Assessment** or **Assessment + Governance**. We recommend selecting *Assessment* since it will allow you to run Test Customer 1 Assessments while only providing Test Customer 1 with the minimum levels of access. Selecting *Assessment + Governance* will provide the same experience and functionality as *Assessment*. 

> 🚧 Note:
>
> As of **August 2023** the above statement is true -- however, in future updates there will be notable differences between the *Assessment* and *Assessment + Governance* options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

5. Select the **Parent Billing Account** option in the *Account Type* field.

![](https://files.readme.io/8921afb-gp3.PNG "gp3.PNG")

7. Select the required option in the *Authentication Protocol* field. The options are: **OAuth2** and **Service Account**.
8. Add the **Currency** type. 
9. Click **Next**.

![](https://files.readme.io/6aa42d4-gp4.PNG "gp4.PNG")

10. Provide the necessary details explained in the *Pre-onboarding* section earlier based on the option selected in the *Authentication Protocol* field (*Client ID, Client Secret, Scope, Project ID, Redirect URI, Authorization Code, Bucket Name, Billing Account ID,* and *Dataset ID* **OR** *Bucket Name, Billing Account ID, Dataset ID, Project ID,* and *Credentials File (JSON)*).
11. Click the **Validate** button.

![](https://files.readme.io/3bcf3fd-gp5.PNG "gp5.PNG")

12. The **Advanced Settings** section will be displayed with additional fields (*Name* and *Scope*).
13. Modify the pre-populated name of the account in the *Name* field, if required.
14. Select the required option in the *Scope* field. The options are: **Account, Private,** and **Tenant**.
15. Click the **I'm Done** button.

After all the previous steps are completed, your GCP Project will be onboarded successfully into Test Customer 1. Any relevant insights and information about the resources available in the GCP Project will be populated under each of the available cloud governance pillars in Test Customer 1.

# Onboard a GCP Linked Project

The following steps need to be performed to onboard a **GCP Linked Project**.

1. Click the **Add New** button in the Test Customer 1 dashboard and select **Single Account**.
2. Click **Start Now**.

<Image align="center" className="border" border={true} src="https://files.readme.io/debf508-c1.png" />

3. Select the **GCP** option in the *Public Cloud* field.
4. Click the **Get Started** button.

<Image align="center" className="border" border={true} src="https://files.readme.io/4df36c0-c2.png" />

5. Under *Access type*, you can select **Assessment** or **Assessment + Governance**. We recommend selecting *Assessment* since it will allow you to run Test Customer 1 Assessments while only providing Test Customer 1 with the minimum levels of access. Selecting *Assessment + Governance* will provide the same experience and functionality as *Assessment*. 

<Image align="center" className="border" border={true} src="https://files.readme.io/acb3108-c3.png" />

> 🚧 Note:
>
> As of **August 2023** the above statement is true -- however, in future updates there will be notable differences between the *Assessment* and *Assessment + Governance* options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

6. Select the **Linked Project Account** option in the *Account Type* field.
7. Select the required option in the *Authentication Protocol* field. The options are: **OAuth2** and **Service Account**.
8. Click **Next**.

<Image align="center" className="border" border={true} src="https://files.readme.io/a7e826b-c4.png" />

9. Provide the necessary details (*Client ID, Client Secret, Scope, Project ID, Redirect URI,* and *Authorization Code* **OR** *Hierarchy Scope, Project ID/Folder ID, Credentials File (JSON)*) explained in the *Pre-onboarding* section based on the option selected in the *Authentication Protocol* field.

If the **Service Account** option is selected in the *Authentication Protocol* field, the *Hierarchy Scope* field will be available and must be configured as follows. 

10. In the *Hierarchy Scope* field, select the required option based on your need as explained below. The option is **Project**.
    1. **Project:** This option will enable a specific GCP project to be onboarded. Specify the ID of the GCP Project in the *Project ID* field. 

11. Click the **Validate** button.

<Image align="center" className="border" border={true} src="https://files.readme.io/09885c9-c5.png" />

12. The **Advanced Settings** section will be displayed with additional fields (*Name, Master Account,* and *Scope*).

13. Modify the pre-populated name of the account in the *Name* field, if required.

14. Select the required account in the *Master Account* drop-down list.

15. Select the required option in the *Scope* field. The options are: **Account, Private,** and **Tenant**.

16. Click the **I'm Done** button.

After completing the previous steps, the GCP Project will be onboarded successfully into Test Customer 1. Any relevant insights and information about the resources available in the GCP Project will be populated under each of the cloud governance pillars available in Test Customer 1.

# Onboard a GCP Linked Project - Organization/Folder Scope

The following steps need to be performed to onboard a **GCP Linked Project with Organization/Folder scope:**

1. Click the **Add New** button in the Test Customer 1 dashboard and select **Single Account**.
2. Click **Start Now**.

<Image align="center" className="border" border={true} src="https://files.readme.io/876b561-c6.png" />

3. Select the **GCP** option in the *Public Cloud* field.
4. Click the **Get Started** button.

<Image align="center" className="border" border={true} src="https://files.readme.io/2818377-c7.png" />

5. Under *Access type*, you can select **Assessment** or **Assessment + Governance**. We recommend selecting *Assessment* since it will allow you to run Test Customer 1 Assessments while only providing Test Customer 1 with the minimum levels of access. Selecting *Assessment + Governance* will provide the same experience and functionality as *Assessment*. 

<Image align="center" className="border" border={true} src="https://files.readme.io/a49cf56-c8.png" />

> 🚧 Note:
>
> As of **August 2023** the above statement is true -- however, in future updates there will be notable differences between the *Assessment* and *Assessment + Governance* options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

6. Select the **Linked Project Account** option in the *Account Type* field.
7. Select the required option in the *Authentication Protocol* field. The options are: **OAuth2** and **Service Account**.
8. Click **Next**.

<Image align="center" className="border" border={true} src="https://files.readme.io/46ea623-c9.png" />

9. Provide the necessary details (*Client ID, Client Secret, Scope, Project ID, Redirect URI,* and *Authorization Code* **OR** *Hierarchy Scope, Project ID/Folder ID, Credentials File (JSON)*) explained in the *Pre-onboarding* section based on the option selected in the *Authentication Protocol* field.

If the **Service Account** option is selected in the *Authentication Protocol* field, the *Hierarchy Scope* field will be available and must be configured as follows:

10. In the *Hierarchy Scope* field, select the required option based on your need as explained below. The options are: **Project, Folder,** and **Organization**.
    1. **Project:** This option will enable a specific GCP project to be onboarded. Specify the ID of the GCP Project in the *Project ID* field. 
    2. **Folder:** This option will enable the GCP projects that are available within a *Folder* (departments or teams within an organization) in GCP to be onboarded. Specify the ID of the GCP folder in the *Folder ID* field. 
    3. **Organization:** This option will enable all the GCP projects that are available within an *Organization* in GCP to be onboarded.
       > 📘 Note:
       >
       > GCP Projects must have access to the specified *service account*. While onboarding a *Folder* or *Organization* from GCP, only the GCP Projects that have access to the specified *service account* will be onboarded.

11. Click the **Validate** button.

<Image align="center" className="border" border={true} src="https://files.readme.io/45e2cba-c10.png" />

12. The **Advanced Settings** section will be displayed with additional fields (*Name, Master Account,* and *Scope*).

13. Modify the pre-populated name of the account in the *Name* field, if required.

14. Select the required account in the *Master Account* drop-down list.

15. Select the required option in the *Scope* field. The options are: **Account, Private,** and **Tenant**.

16. Click the **I'm Done** button.

After completing the previous steps, the GCP Project will be onboarded successfully into Test Customer 1. Any relevant insights and information about the resources available in the GCP Project will be populated under each of the cloud governance pillars available in Test Customer 1.
