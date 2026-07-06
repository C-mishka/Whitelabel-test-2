---
title: ' Organization Benchmark Report'
excerpt: >-
  Analyze and benchmark cloud cost performance across portfolios, services,
  regions, and cloud providers using Test Customer 1's FinOps module.
deprecated: false
hidden: true
metadata:
  robots: index
category:
  uri: REPORTS
---
## Feature Overview

The Organization Benchmark Report is a cross-portfolio analytics feature within Test Customer 1's **FinOps** module that enables users to analyze and compare cloud cost performance across portfolios, services, regions, and cloud providers. It is most relevant when you need a unified view of cost health across an entire organization — particularly for identifying which portfolios are driving cost anomalies, optimization gaps, or allocation inefficiencies.

This feature is most valuable to **FinOps Account Admins** and **FinOps Practitioners** who need to benchmark cloud spending against revenue, evaluate cost allocation coverage, and track optimization progress at scale. It is not a budget management or forecasting tool — it provides comparative benchmarking metrics, not spending controls or projections.

> **Note:** The Organization Benchmark Report is available under the **My Reports** section. You must have at least one portfolio configured and cloud accounts onboarded into Test Customer 1 before meaningful data will appear in the report.

## How It Works

The Organization Benchmark Report aggregates cost data across all portfolios in your tenant and presents it through four key benchmark dimensions: Cost Per Revenue, Cost Allocation, Cost Anomaly, and Cost Optimization. When you open the report, Test Customer 1 calculates each benchmark metric as a percentage across all portfolios and surfaces the results as top-level summary blocks and comparative graphs. From there, you can drill into service-level, region-level, and cloud-provider-level breakdowns to understand where costs are concentrated and how portfolios compare against each other. You can also apply filters to narrow the view to specific portfolios, services, or regions. The data shown reflects cost activity for the current reporting period and updates as new billing data is ingested.

## Prerequisites

Before you begin, ensure the following:

**Role**: You have the **FinOps Account Admin** or **FinOps Practitioner** role assigned in Test Customer 1. [VERIFY: confirm minimum role required to access My Reports > Cost Analytics]

**Prior setup**: At least one portfolio has been configured in your Test Customer 1 tenant.

**Cloud accounts**: One or more cloud accounts (AWS, Azure, GCP, or OCI) have been onboarded and are actively reporting cost data.

**Access**: You can navigate to `Reports` in the left navigation pane of Test Customer 1.

## Viewing the Organization Benchmark Report

Navigate to `Reports > My Reports > Cost Analytics > Organization Benchmark Report`.

<Image align="center" border={true} src="https://files.readme.io/4fa9172377723bf2b42bf2dfe3f0fb58bd2d37416084f499036419abe3988d93-e1.png" className="border" />

The Organization Benchmark Report opens, displaying summary blocks at the top and a series of comparative graphs below.

### Step 1: Review the Summary Benchmark Blocks

Review the four benchmark blocks at the top of the screen:

**Cost Per Revenue (%)**, **Cost Allocation (%)**, **Cost Anomaly (%)**, and **Cost Optimization (%)**.

<Image align="center" border={true} src="https://files.readme.io/7c79e058127a44d22f84841cb887d369ab122a5ab0641d3c96d004ce888bcd83-e2.png" className="border" />

Each block displays:

**Cost percentage**: The current benchmark value for that dimension.

**Status**: An indicator of whether the metric is within acceptable range.

**Average percentage**: The average across all portfolios.

**Trend arrow**: A green arrow indicating whether the metric is increasing or decreasing.

### Step 2: Review Portfolio Comparison Graphs

Scroll down to review the four **Top Portfolios** graphs, one for each benchmark dimension.

<Image align="center" border={true} src="https://files.readme.io/724574590d8ca5ad26bb5eea19c35a11e38ad47cb777a0e5f0759af0cf90c310-e3.png" className="border" />

The four graphs display:

**Portfolio Comparison (%) — Top Portfolios**: Shows revenue percentage and cloud cost for each portfolio in your tenant

**Cost Allocation (%) — Top Portfolios**: Shows the allocation percentage per portfolio, highlighting portfolios with untagged or unallocated spend

**Cost Anomaly Impact (%) — Top Portfolios**: Shows the anomaly percentage per portfolio, identifying portfolios with the highest unexpected cost deviations

**Cost Optimization (%) — Top Portfolios**: Shows the optimization percentage per portfolio, indicating how much savings potential exists

### Step 3: Review Service-Level Spend Graphs

Scroll to the **Spend Distribution by Service** and **Service-Wise Cloud Spend by Portfolio** graphs.

<Image align="center" border={true} src="https://files.readme.io/ac0cccec8c5e787fa7f04a20134b6b63f8c1a13c458a18948356c2b4208ae813-e4.png" className="border" />

**Spend Distribution by Service**: Shows cost percentage values for each cloud service across your organization.

**Service-Wise Cloud Spend by Portfolio**: Shows the service cost percentage broken down by service and portfolio combination.

### Step 4: Review Region-Level Spend Graphs

Scroll to the **Spend Distribution by Region** and **Region-wise Cloud Spend by Portfolio** graphs.

<Image align="center" border={true} src="https://files.readme.io/fcd05134cfd43a9086bd77f1a0f1a32ad20137d432c9fcade78f57f24a617528-e5.png" className="border" />

**Spend Distribution by Region**: Shows the cost percentage attributed to each cloud region.

**Region-wise Cloud Spend by Portfolio**: Shows the cost percentage broken down by region and portfolio combination.

### Step 5: Review Cloud Provider Comparison Graphs

Scroll to the two **Comparison by Cloud Provider** graphs.

<Image align="center" border={true} src="https://files.readme.io/d720f3ff8a793668c2c3df4439648523728a51fcc7a6b1b6a51f8261b1a67bfc-e6.png" className="border" />

The first graph shows the overall cost percentage attributed to each cloud provider (AWS, Azure, GCP, OCI).

The second graph shows the cost percentage broken down by cloud provider and portfolio.

### Step 6: Apply Filters (Optional)

Click the **Filters** pane to expand it and apply filters to narrow the report view.

<Image align="center" border={true} src="https://files.readme.io/4abc57b8f9a8337fb74c7514fe0b174ddc6bec143af0c6cb2331bcbd62477611-e6.png" className="border" />

Select specific values for the available filter fields and click **Apply**. The graphs update to reflect only the selected values.

> **Tip:** To reset all filters and return to the full organization view, click **Clear Filter**.

## Frequently Asked Questions

### Q: Why are some benchmark blocks showing 0% or no data?

This typically occurs when there is insufficient cost data for the reporting period — for example, if accounts were onboarded recently or if no portfolios have been configured. Ensure your cloud accounts have been onboarded and that billing data has had time to propagate. If accounts are onboarded but the report still shows no data, verify that the accounts are actively reporting under `FinOps > Cost` before re-opening the report.

### Q: Can I filter the report by a specific cloud provider?

Yes. Expand the **Filters** pane and select your desired cloud provider from the available filter fields. The graphs will update to show data only for the selected provider. To compare multiple providers, select all relevant options before clicking **Apply**.

### Q: What is the difference between Cost Per Revenue (%) and Cost Allocation (%)?

**Cost Per Revenue (%)** measures cloud spending as a proportion of revenue — it reflects how efficiently cloud costs map to business output. **Cost Allocation (%)** measures the percentage of cloud costs that have been tagged and attributed to specific portfolios or cost centers. A low Cost Allocation percentage indicates there is untagged or unallocated spend that needs to be mapped.

### Q: How frequently is the report data updated?

The Organization Benchmark Report reflects cost data as it is ingested from connected cloud accounts. [VERIFY: confirm the exact data refresh frequency — daily, near-real-time, or on-demand]

### Q: Can I export the Organization Benchmark Report?

[VERIFY: Confirm whether an Export option is available on this report and what formats are supported (CSV, PDF, etc.)]

## Troubleshooting

### Graphs show no data after opening the report

**Cause:** No cloud accounts are onboarded, no portfolios are configured, or billing data has not yet been ingested for the current reporting period.

**Solution:**

Navigate to `FinOps > Cost` and verify that cost data is visible for your accounts.

Confirm that at least one portfolio has been configured in your tenant.

If accounts were recently onboarded, wait for the next billing data sync cycle and then reload the report.

If cost data is visible in other FinOps views but not in this report, contact Test Customer 1 support and provide your tenant ID, account names, and the date you first expected data to appear.

### Filters are not updating the graphs as expected

**Cause:** Multiple filter values may be conflicting, or the selected filter combination may have no matching cost data.

**Solution:**

Click **Clear Filter** to reset all filters to their default state.

Confirm that the filter combination you intend to apply has corresponding data (for example, that the selected portfolio has spend in the selected region).

Re-apply one filter at a time to identify which selection is causing the unexpected result.

If the graphs remain unchanged after clearing filters and reloading, contact Test Customer 1 support with your tenant ID and a description of the filter values applied.

### Benchmark percentages appear unexpectedly high or low

**Cause:** This can occur if revenue data has not been configured for Cost Per Revenue calculations, or if a large anomalous cost event has skewed the averages for the current period.

**Solution:**

Verify that revenue data has been configured for your tenant, as this is required for the **Cost Per Revenue (%)** metric to calculate accurately. [VERIFY: Confirm the navigation path for configuring revenue data in Test Customer 1]

Review the **Cost Anomaly Impact (%) — Top Portfolios** graph to check whether a spike in one portfolio is influencing the overall average.

Use the **Filters** pane to isolate specific portfolios and determine whether the anomaly is localized or organization-wide.

## Related Resources

[FinOps Reports Overview](https://docs.corestack.io/docs/cost-reports)  [VERIFY: Add link to the FinOps Reports landing page in ReadMe]

[Understanding Cost Anomaly Detection](https://docs.corestack.io/docs/cost-anomaly-dashboard)  [VERIFY: Add link to the Cost Anomaly guide]

[Test Customer 1 Cloud Account Onboarding](https://docs.corestack.io/docs/onboarding)  [VERIFY: Add link to the onboarding guide]
