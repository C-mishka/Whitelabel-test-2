---
title: Anomaly Dashboard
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
  uri: FinOps
---
---
title: "Anomaly Dashboard"
slug: "cost-anomaly-detection-1"
hidden: true
createdAt: "2022-11-23T05:45:54.531Z"
updatedAt: "2022-12-02T12:52:14.795Z"
---

This section guides you to configure the detection of cost anomalies in your cloud account using Test Customer 1.

# Cost Anomaly Detection

The **Cost Anomaly** feature in Test Customer 1 is used to detect any abnormal costs incurred in a cloud account. Anomalies can be detected if the actual spend is higher than the expected spend. Anomaly trends will be shared with users, who can take preventive actions accordingly.

A cost anomaly is detected through the billing data provided by the cloud provider. Anomalies identified through billing data takes approximately 24 - 48 hours to identify depending on the cloud provider, since there is a wait time involved with billing data being shared by the cloud provider. For a particular resource category, the cost data for at least 15 days is used to detect any cost anomalies. The anomaly algorithm runs on a **daily basis**, processing **up to 60 days** of cost data.

Users can view the following section for Cost Anomaly in Test Customer 1:

* ***Cost Anomaly (Billing) - Summary***

After a cost anomaly is identified, an email notification is sent to the user as per the notification settings updated by them. The user can then take the required remediation steps from their end to manage their costs as per their preferences.

## Cost Impact Definition

Below are the definitions for each term you’ll see as part of the Cost Anomaly feature:

1. **Actual spend:** The amount actually spent on a particular resource or service. 
2. **Expected spend:** The forecasted cost predicted by an AI service.  
3. **Cost impact:** The difference between the actual spend and the expected spend. The platform excludes any deviations that fall within the acceptable range defined by the anomaly detection algorithm's upper and lower limits. 
4. **Sensitivity:** The sensitivity parameter is key to tuning the detection results. In general, a high sensitivity value means the model is more sensitive to outliers and is likely to identify more anomalies. A low sensitivity value usually means the model will tolerate minor outliers. The **sensitivity number** is crucial in deciding the expected spend. This parameter is configurable at tenant level and cloud account levels. Refer to **[Configuration for Sensitivity](https://docs.corestack.io/v4.3/docs/anomaly-dashboard#configuration-for-cost-anomaly)** to know about the configuration steps. 

Refer to the example of logic or calculation given below that is used to detect cost anomalies: 

* Actual spend = 1301 
* Expected spend = 1200 
* Cost Impact = Actual spend - Expected spend = 1301 – 1200 = 101

## View Cost Anomaly by Billing

There are different options available to view cost anomalies as per the available billing data. The ***Cost Anomaly (Billing) – Summary*** section displays the following graphs and bar charts:

* ***Cost Impact by Cloud Provider***
* ***Cost Impact by Cloud Account***
* ***Cost Impact by Product Category***
* ***Cost Impact by Resource Category***

Perform the following steps in the platform to view cost anomalies:

1. Click **Cost > Anomaly Dashboard**.
2. In the **Tenant** list, click to select a tenant.
3. In the **Cloud Provider** list, click to select the appropriate option(s), and then click **Ok**.
4. In the **Currency** list, click to select an appropriate currency.
5. In the **Time Range** list, click to select the time period for which the cost anomaly needs to be viewed.

   <Image align="center" className="border" border={true} src="https://files.readme.io/257fac2-b4.png" />

The ***Total Cost Impact***, ***Total Anomalies***, ***Cost Impact by Cloud Provider***, ***Cost Impact by Cloud Account***, ***Cost Impact by Product Category***, and ***Cost Impact by Resource Category*** for the selected cloud account will be displayed. These details are based on the billing information provided by the cloud provider.

* ***Total Cost Impact:*** This shows the cost impact for multiple anomalies detected within a specific time period, and according to other filters chosen by the user.
* ***Total Anomalies:*** This shows the total number of anomalies identified.
* ***Cost Impact by Cloud Provider:*** This is a graph that shows the trend of cost impact within a set time period. For example, in the graph shown below, the cost impact trend for the month of June is displayed. Users can also see the cost impact amount for a particular date.
* **Cost Impact by Cloud Account:** This bar chart shows the cost impact as per different cloud accounts.
* **Cost Impact by Product Category:** This bar chart shows the cost impact as per different product categories.
* **Cost Impact by Resource Category:** This bar chart shows the cost impact as per different resource categories.

<Image align="center" className="border" border={true} src="https://files.readme.io/3652ee2-b6.png" />

The horizontal bar charts are shown in descending order of cost impact – that is, the cloud account, product category, or resource category with the highest cost impact shows on the top and the one with lowest cost impact shows at the bottom.

<Image align="center" className="border" border={true} src="https://files.readme.io/29e55bd-b5.png" />

> 📘 Note:
>
> For the **Cost impact by Cloud Account** chart, users can click any of the blue horizontal bar, and can view different charts that shows the root cause of the cost anomaly, that is, they can view -- **Cost Impact by Cloud Account**, **Cost Impact at Product & Resource Categories**, and **Cost Impact by Cloud Provider - Detailed View**.

6. On the ***Cost Impact by Cloud Provider*** graph, click any red dot (Cost Anomaly) to view more details. The **Cost Anomaly – Root Cause** section displays details about the root cause of an anomaly. Users can also view the **Cost Impact at Product & Resource Categories** graph and **Cost Impact by Cloud Provider - Detailed View**.\
   In the **Cost Impact at Product & Resource Categories** graph, the **product categories** are listed on the left side and the **resource categories** are listed on the right side. A user can click any product category to view the list of resource categories related to it. Alternately, a user can click a resource category to view the product category mapped to it.

<Image align="center" className="border" border={true} src="https://files.readme.io/329defe-b7.png" />

7. To view the **Cost Impact at Product & Resource Categories** chart for specific cloud account(s), a user can select the appropriate option(s) in the **Cloud Account** list and then click **Ok**.\
   The ***Cost Impact at Product & Resource Categories*** chart will be displayed as per the options selected. The **Cost Impact by Cloud Provider - Detailed View** section shows the cost details in tabular format. Users can view Date, Tenant, Cloud Provider, Cloud Account, Product Category, Resource Category, and Cost Impact details.

> 📘 Note:
>
> * Users can expand a particular chart to get an enlarged view.
> * Users can click the **ellipses** for a particular chart and then click **Export config** to download the chart details.
> * To download chart details in CSV/PNG format, users can click the **ellipses > Download > CSV or PNG** for a particular chart.
> * In the ***Cost Impact at Product & Resource Categories*** chart and **Cost Impact by Cloud Provider - Detailed View** table, to view the chart in another format, click the **ellipses > View As** > select an option -- **Line** or **Flow** or **DataTable**.
> * Users can click the **Table Column Selector** option at the bottom-right side of the **Cost Impact by Cloud Provider - Detailed View** table, rearrange the order of columns and select/deselect the column that will be displayed in the table.

## Configuration for Sensitivity

Cost Anomaly settings can be configured at the ***tenant and cloud account levels***. Users can modify the sensitivity number and set it as per their needs in order to help detect anomalies. 

Users can configure tenant settings that will apply to all accounts. If users wish to override the tenant-level settings, they can define specific settings at the cloud account level.

### Tenant Level Configuration

Perform the following steps to configure sensitivity:

1. Navigate to the following path:
   * Tenant level: **Settings > Tenants > Tenants >  select a tenant > Cloud Account Settings > View Full Settings > Cost**
2. Click to move the slider to right to enable Cost Anomaly at the tenant level.
3. Click **Edit**.

<Image align="right" className="border" width="800px" border={true} src="https://files.readme.io/d366aef-c2.png" />

4. To edit the sensitivity number, click the **pencil icon**.
5. In the **Sensitivity** box, type the desired number if it needs to be changed.

<Image align="center" className="border" border={true} src="https://files.readme.io/71a5097-c3.png" />

By default, the sensitivity is set to **70**. If you want to change the sensitivity number, then you can modify it.

### Cloud Account Level Configuration

Perform the following steps to configure sensitivity: 

1. Navigate to the following path:
   * Cloud Account Level: **Governance > Account Governance > Cloud Accounts >** identify the account for which sensitivity configuration needs to be made > click **ellipses** under **Actions** column > **View** > **FinOps**
2. Expand the **Cost Anomaly** section. 
3. Ensure that **Anomaly Detection Sensitivity** field is enabled (the slider is on the right side). 
4. In the **Resource Category Sensitivity** box, the settings are applied by default. If you want to edit the default setting, add the sensitivity based on which anomaly would be detected.
5. Click **Save**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/2a97003-b1.png" />

## Cost Anomaly – Email Notifications

### Overview

In the platform, the email notification settings for cost anomalies can be done at the **tenant level** and **cloud account level**. An email notification is sent to users whenever a cost anomaly is detected – that is, when the cost spent value goes above the threshold value, then an anomaly is detected, and an email notification is sent to users with all the relevant details.

Users can configure tenant settings that will apply to all accounts. If users wish to override the tenant-level settings, they can define specific settings at the cloud account level.

The email notifications are sent within **24–48 hours** of detection. Users can then take action accordingly based on the anomaly details provided to them.

Refer to the sample notification email shown below. The anomaly details can be viewed in the email.

<Image align="center" className="border" border={true} src="https://files.readme.io/153d59c-b2.png" />

The email shows the date when the cost anomaly occurred, cost impact amount, cloud account name, cloud provider type, cloud account ID, tenant name, product category, resource category, expected spend, cost spend, sensitivity percentage, etc.

> 📘 Note:
>
> For GCP accounts, the notifications are sent within 6-24 hours and for other accounts, the notifications are sent between 24-48 hours.

### Tenant Level Configuration for Email Notifications

Perform the following steps to set up cost anomaly email notifications:

1. Navigate to the following path:
   * For Tenant level: **Settings > Tenants > Tenants tab > select a tenant > Cloud Account Settings > View Full Settings > Cost** tab **> Cost Anomaly**.
2. Click to move the slider to right to enable Cost Anomaly at tenant levels.
3. Click **Edit**.
4. In the **NOTIFICATION SETTINGS** section, click to select **Email Address** and **Webhook** or either of these options.

   <Image align="center" className="border" border={true} src="https://files.readme.io/f820cc3-c1.png" />

Based on the selected options, field(s) will be displayed below.

5. In the **Email Addresses** box, type the relevant email addresses of the recipients.
6. In the **Webhook** box, type the URL of platforms where the integration is enabled.
7. Click **SAVE & CLOSE**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/2d71a86-a1.png" />

### Account Level Configuration for Email Notifications

Perform the following steps to set up cost anomaly email notifications:

1. Navigate to the following path:
   * Cloud Account Level: **Governance > Account Governance > Cloud Accounts >** identify the account for which notification configuration needs to be made > click **ellipses** under **Actions** column > **View** > **FinOps**
2. Expand the **Cost Anomaly** section. 
3. In the **Notification** section, click **Configure**. The **Notifications Settings** dialog box appears. 
4. Select the **Enable Notification** checkbox. The **Email Address, Webhook,** and **Microsoft Teams Webhook** fields are displayed and needs to be filled based on the need.
   * In the **Email Address** box, type the email address of the user(s) and click **Add**. 
   * In the **Webhook** box, type the webhook link(s) and click **Add**. 
   * In the **Microsoft Teams Webhook** box, type the URL(s) for Microsoft Teams Webhook and click **Add**. 
5. Click **Save & Apply**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/be680c0-b3.png" />
