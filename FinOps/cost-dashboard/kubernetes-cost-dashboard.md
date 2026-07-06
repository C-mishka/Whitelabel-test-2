---
title: Kubernetes Cost Dashboard
excerpt: >-
  This guide will take you through the various widgets for Kubernetes (K8s) Cost
  Dashboard in Test Customer 1.
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: FinOps
---
# Introduction

In this guide, you will learn about different Kubernetes widgets, how to view drilldown details, and effectively monitor your K8s costs. The Kubernetes cost dashboard is generated from the data that is collected by the agent from the end-user's clusters. The cost dashboards are used for financial analysis and decision making.

# Navigate to K8s Dashboard

Perform the following steps to navigate to Kubernetes dashboard:

### 1. Navigate to FinOps

On the left navigation pane, click **FinOps**.

### 2. Select Dashboard in the Menu

Click **Dashboard**.

### 3. Select a Kubernetes Dashboard

In the drop-down list that appears on the top-left corner of the screen, click to select **AWS EKS (K8) Cost Dashboard**.

### 4. Global Filters

The global filters appear on top of the K8s dashboard and it includes -- **Time, Granularity, Currency**, and **Metrics**.

### 5. Change Value Options for Global Filter

Users cannot remove global filters, but they can change the existing value and select specific values as per need. For example, in the **Metrics** filter, click the drop-down list and select another option. The widgets will show updated details as per the selected values.

### 6. Add Custom Filter

Click **ADD+** to add custom filters.

### 7. Select Filter Type

Select the type of filter. For example, select **Region ID** as the filter.

### 8. Select Filter Values

After adding the filter, click the drop-down list and select relevant options. After finalizing the options, click **Ok**. The details in the widgets are displayed as per the selected options. Users can use **ADD+** and add multiple filters.

# View K8s Widgets

The **AWS EKS (K8s) Cost Dashboard** shows the following Kubernetes widgets.

## K8s Cost Trend Widget

View the **K8s Cost Trend** widget that shows the cost spend for a defined time period.

<Image alt="View K8s Cost Trend Widget" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F5THiikMSaJZKf9rQXSreYM%2FarXHjQ644E1WfXXKCLobbj_doc.png?alt=media&token=d460aae4-41e0-4007-a266-d272a16a4126" />

In the **K8s Cost Trend** widget, click the **Group By** drop-down list and select an option. The widget shows details as per the selected options. The **Total K8s Spend** widget on the right side of the **K8s Cost Trend** widget shows the total cloud spend for the selected days.

Hover the mouse pointer over the “**I**” symbol to view a summary of cloud spend.

<Image alt="Cloud Spend Summary" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F5THiikMSaJZKf9rQXSreYM%2F5bQ4r6hRTsvQUus1cAh9bP_doc.png?alt=media&token=4c77df0a-59be-4592-8aca-5f4052550ca2" />

### View Drilldown Details

Click the “**I**” symbol to view drilldown details. The drilldown details appear on a new pop-up screen and you can click on a data point to drill down further. The details are displayed just right below the chart on which you had clicked a data-point.

<Image alt="View Drilldown Details" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F5THiikMSaJZKf9rQXSreYM%2Fq47JAxBmtcMJFd4D19Xm8c_doc.png?alt=media&token=da2e9e6c-01e9-47ac-9190-27fcc68f09b4" />

## K8s Cost Spend by Cluster Widget

View the **K8s Cost Spend by Cluster** widget. This widget shows the cost spend details for clusters during a defined time period.

<Image alt="View K8s Cost Spend by Cluster Widget" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F5THiikMSaJZKf9rQXSreYM%2F4R6fAWZMvfhiYD49Y7e4xK_doc.png?alt=media&token=a4c36ab0-ced0-4395-966e-105d7831b410" />

In the **Group By** drop-down list, select an option to apply to the widget and the details in the widget will be displayed accordingly. View the **Top Cluster** widget that appears on the right side of the **K8s Cost Spend by Cluster** widget. This widget shows the total cloud spend and the highest cost spend by a cluster.

<Callout icon="📘" theme="info">
  **Note:** Hover the mouse pointer over the “**I**” symbol to view a summary of cloud spend and click the “**I”** symbol to view drilldown details.
</Callout>

## K8s Cost Spend by Department Widget

View the **K8s Cost Spend by Department** widget. This widget shows the cost spend for a time-period as per the department.

<Image alt="View K8s Cost Spend by Department Widget" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F5THiikMSaJZKf9rQXSreYM%2F9rxNKQsp6wyvne36YMX5zr_doc.png?alt=media&token=b0dfec5b-0a65-4512-b36e-7f3213bc894b" />

In the **K8s Cost Spend by Department** widget, in the **Group By** drop-down list, click to select an option. The widget will show details as per the selected option. The **Top Department** widget that appears on the right side of the **K8s Cost Spend by Department** widget shows the department having highest cost spend along with the total cost spend of the department.

<Callout icon="📘" theme="info">
  **Note:** Hover the mouse pointer over the “**I**” symbol to view a summary of cloud spend and click the “**I**” symbol to view drilldown details.
</Callout>

## K8s Cost Spend by Pod Widget

View **K8s Cost Spend by Pod** widget. This widget shows the cost spend by pods over a time period.

<Image alt="View K8s Cost Spend by Pod Widget" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F5THiikMSaJZKf9rQXSreYM%2FrqruBgdD5oDnStLjyRdHec_doc.png?alt=media&token=842b0564-88d1-4356-bd3d-0c05bf58e843" />

In the **Group By** drop-down list, click to select an option that will be applied to the widget and details will be displayed accordingly. View the **Top Pod widget** on the right side of the **K8s Cost Spend by Pod** widget. This widget shows the total cloud spend over a time period, along with the top cost spend by a pod.

<Callout icon="📘" theme="info">
  **Note:** Hover the mouse pointer over the “**I**” symbol to view a summary of cloud spend and click the “**I**” symbol to view drilldown details.
</Callout>

## K8s Cost Spend by Namespace Widget

View the details in the **K8s Cost Spend by Namespace** widget. This widget shows the cost spend details over a time period as per namespace.

<Image alt="View K8s Cost Spend by Namespace Widget" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F5THiikMSaJZKf9rQXSreYM%2FqZJQKkHB8PvZwNDouW9Fof_doc.png?alt=media&token=5c8d734f-1c70-4e32-a608-6a545eb0b0fc" />

In the **K8s Cost Spend by Namespace** widget, in the **Group By** drop-down list, click to select an option. The widget will show details as per the selected options. View the **Top Namespace** widget on the right side of the **K8s Cost Spend by Namespace** widget. This widget shows the total cloud spend for the selected days, along with the top cost spend by the namespace.

<Callout icon="📘" theme="info">
  **Note:** Hover the mouse pointer over the “**I**” symbol to view a summary of cloud spend and click the “**I**” symbol to view drilldown details.
</Callout>

## K8s Cost Spend by Workload Type Widget

View the **K8s Cost Spend by Workload Type** widget. This widget shows the cost spend for different workload types over a time period.

<Image alt="View K8s Cost Spend by Workload Type Widget" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F5THiikMSaJZKf9rQXSreYM%2FpiQ1zTsRcu8DQxvFZCLPKq_doc.png?alt=media&token=884be4b2-a515-4057-9271-071ec55f2441" />

In the **Group By** drop-down list, click to select an option as per which you would like to view the details in the widget. The widget will show details as per the selected options. View the **Top Workload Type** widget on the right side of the **K8s Cost Spend by Workload Type** widget. This widget shows the total cloud spend and the cost spend for the top workload type.

<Callout icon="📘" theme="info">
  **Note:** Hover the mouse pointer over the “**I**” symbol to view a summary of cloud spend and click the “**I**” symbol to view drilldown details.
</Callout>

## K8s Cost Spend by Utilization Type Widget

View the **K8s Cost Spend by Utilization Type** widget. This widget shows the cost utilization for a time period.

<Image alt="View K8s Cost Spend by Utilization Type Widget" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F5THiikMSaJZKf9rQXSreYM%2Fnjv1kkCABuotmxKcLkJzyW_doc.png?alt=media&token=3d666675-009a-4673-b984-344435def7d7" />

In the **Group By** drop-down list, click to select an option as per which details will be displayed in the widget. The **Top Utilization Type** widget appears on the right side of the **K8s Cost Spend by Utilization Type** widget. This widget shows the total cloud spend and the cost spend by top utilization type.

<Callout icon="📘" theme="info">
  Note: Hover the mouse pointer over the “**I**” symbol to view a summary of cloud spend and click the “I****” symbol to view drilldown details.
</Callout>

## K8s Cost Spend by Resource Type Widget

View the **K8s Cost Spend by Resource Type** widget. This widget shows the cost spend over a time period as per different resource types.

<Image alt="View K8s Cost Spend by Resource Type Widget" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F5THiikMSaJZKf9rQXSreYM%2FrCMfuKgLiDBgpjLCJep7ND_doc.png?alt=media&token=5b6c32f4-0273-432f-8ec5-8f559ccb9c56" />

In the **Group By** drop-down list, click to select an option as per which details will be displayed in the widget. The **Top Resource Type** widget appears on the right side of the **K8s Cost Spend by Resource Type** widget. This widget shows the total cloud spend and the cost spend by top resource type.

<Callout icon="📘" theme="info">
  **Note:** Hover the mouse pointer over the “**I**” symbol to view a summary of cloud spend and click the “**I**” symbol to view drilldown details.
</Callout>

# Additional Actions on Widgets

Users can perform some additional actions on the widgets as per their need.

## Table View

Click the **Table View** icon to view the widget in tabular format.

## Chart View

Click the **Chart View** icon to view the widget in graphical format.

## View Drilldown Details

To view drilldown details in the widget, click a data-point.

The **K8s Cost Trend Drilldown** screen opens and shows the drilldown details. You can continue to click on a data-point to view further drilldown details that appears one below the other on the pop-up screen.

In the drilldown screen, click the **Group By** drop-down list and select an option as per which the charts on the drilldown screen displays details.

Click the **maximize** icon to view an enlarged view of the chart and click it back to get back to the normal view.

Click the **Filter** icon to view the existing global filters and custom filters.

You can use **ADD+** to add custom filters. The **Global** filters cannot be removed, but only their values can be changed. Custom filters can be added and removed as well.

### Actions on Drilldown Screen

On the drilldown screen, click the ellipses for a chart and take any of these additional actions -- **Swap Axis, Subscribe, Limit Data, Download as CSV, Download as PNG**, and **View As**.

## View Filters

Click the **Filter** icon to view/hide filters on the screen.

You can view many filters that are existing for the widget and can also apply custom filters. To apply a custom filter, click **ADD+**.

From the list of options that is displayed, select a filter type. In this case, **K8s Customer ID** is selected. For the custom filter you have added, enter or type a value. Some of the custom filters will show a drop-down list wherein the users must select relevant values. The widget will show details as per the applied filters.

To add another custom filter, click **ADD+**. Select the filter type as **K8s Utilization Type**. Click the drop-down list and select appropriate options for the filter. After that, click **Ok** to confirm your selection.

## Swap Axis

On the widget, click the ellipses and select the **Swap Axis** option to interchange the details in the vertical and horizontal axis.

## View As

To change the existing widget type, click the ellipses for a widget and select **View As**. You can use this option to change the existing widget type into another. For this, select one of the widget types that is displayed and the chart type changes.

## Limit Data

To limit the visibility of data in a widget, click the ellipses and select **Limit Data**. Select an option as per which details will be displayed on the widget. The available options are -- **All Data, Top 5, Top 5 plus others, Top 10, Top 10 plus others, Bottom 5**, and **Botton 5 plus** others.

## Configure Widget

To make any changes in the widget details, click the ellipses for a widget and select **Configure Widget**.

On the **Configure** widget screen, navigate to the step where you would like to make the change and then click **Finish**.

## Other Actions

Click the ellipses and select one of the following actions that you may want to take:

* **Export Config:** Select this option to download the widget configuration details.
* **Cut:** Select this option to cut the selected widget.
* **Copy:** Select this option to copy the selected widget into another location in the dashboard.
* **Subscribe:** Select this option to make changes to the widget subscription details. You can make the changes in the subscription and save the changes.
* **Download as CSV:** Select this option to download the widget details in CSV format.
* **Download as PNG:** Select this option to download the widget details in PNG format.

<br />

<Callout icon="📘" theme="info">
  Note that the **Cloud Account** filter has been renamed to **Account**, and the **Cloud Provider** filter has been renamed to **Provider**.

  For example, if you see the dashboard shown in the screenshot below, the **Parameters** > **Filter** section shows the **Provider** filter for which the value selected is **AWS**.

  To add the **Account** filter, users can click **ADD+** and select **Account**. In the drop-down list that appears, users can select all applicable values, and click **Ok**. Details will be displayed in widgets as per the selected filter(s).

  In every widget that is available within a dashboard, users can click the **Filter** icon that appears on the top-right side of the widget and view the pre-defined filters. The **Provider** filter appears as a pre-defined filter. Users can use the **ADD+** option to add custom filters and they have the option to add the **Account** filter from here.

  <Image align="center" border={true} src="https://files.readme.io/5333e1f787a0b933fb818253c65f821ef7188fc3ce294ee6af067ba816cfa7f0-z5.png" className="border" />
</Callout>