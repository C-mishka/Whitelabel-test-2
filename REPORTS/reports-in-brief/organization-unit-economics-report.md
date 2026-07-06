---
title: Organization Unit Economics Report
excerpt: >-
  Learn how to use the Organization Unit Economics Report in Test Customer 1 FinOps to
  analyze cost efficiency, profitability, and unit economics across portfolios
  and applications.
deprecated: false
hidden: true
metadata:
  robots: index
category:
  uri: REPORTS
---
## Feature Overview

The Organization Unit Economics Report is an analytics report within Test Customer 1's **FinOps** module that provides visibility into cloud cost efficiency relative to business metrics such as revenue, customers, transactions, and users. It is most relevant when your organization needs to measure the profitability of cloud spend across organizational units — not just track absolute costs. This report is most valuable to **FinOps Admins**, **FinOps Practitioners**, and **FinOps Readers** who need to understand cost-per-outcome ratios and identify which portfolios or applications are operating efficiently or inefficiently. It does not provide real-time spend data or cost anomaly detection — those capabilities are available in separate FinOps dashboards.

> **Note:** Business metric inputs (revenue, customer count, transaction volume, user count) must be configured in Test Customer 1 before unit economics values will populate. If KPI blocks show no data, verify that these inputs have been set up for your organization units.

## How It Works

The Organization Unit Economics Report aggregates cloud cost data from connected accounts and maps it against business metric inputs configured for each organizational unit. When the report is accessed, Test Customer 1 calculates unit economics ratios — such as cost as a percentage of revenue or cost per transaction — and presents them across three views: Summary, Portfolio, and Application. Users navigate between these views to analyze efficiency at different levels of granularity, from the organization-wide summary down to individual application performance. The report uses the past six months of data for trend graphs and the most recent billing period for KPI summary blocks.

## Prerequisites

Before you begin, ensure the following:

* **Role**: You have one of the following roles assigned in Test Customer 1: **FinOps Admin**, **FinOps Practitioner**, **FinOps Account Admin**, or **FinOps Reader** (read-only access).
* **Prior setup**: Cloud accounts are onboarded and billing data is available in Test Customer 1.
* **Business metrics**: Revenue, customer, transaction, and user data inputs have been configured for your organizational units — without these, unit economics KPIs will not populate.
* **Access**: You can access **Reports > My Reports** in the Test Customer 1 left navigation.

## Viewing the Organization Unit Economics Report

Navigate to `Reports > My Reports > Cost Analytics > Organization Unit Economics` in the Test Customer 1 left navigation.

<Image align="center" border={true} src="https://files.readme.io/1e1c6a2b8fb6613f59393b7f71bacfee02ca681f697eeaf4b865d78e68ec43b6-e18.png" className="border" />

The report opens in **Summary View** by default. To switch between report types, click the **blue tile** in the top-left corner of the screen and select the view you want: **Summary View**, **Portfolio**, or **Application**.

<Image align="center" border={true} src="https://files.readme.io/a4bc68322b6b7ed52237ce4cb69f68aaf2e0b82d70bb6a778a8486191a5dfa1c-e19.png" className="border" />

### Summary View

The Summary View provides an organization-wide snapshot of unit economics across all connected accounts.

**Step 1: Review the KPI summary blocks**

View the five KPI blocks at the top of the screen: **Total Cost**, **Cost Per Revenue**, **Cost Per Customer**, **Cost Per Transaction**, and **Cost Per User**. Each block displays the current period value alongside the prior month's figure and an arrow indicating whether the metric has increased or decreased.

<Image align="center" border={true} src="https://files.readme.io/94610e8ee224ac67590c9f5c6e0e94ad902738465f061e7ec0882f0efa359ce8-e20.png" className="border" />

**Step 2: Analyze the trend graphs**

Review the four trend graphs below the KPI blocks. Each graph shows the past six months of data for a specific unit economics metric:

* **Cost Per Revenue** — revenue cost trend over six months.
* **Cost Per Transaction** — transaction cost trend over six months.
* **Cost Per User** — user-related cost trend over six months.
* **Cost Per Customer** — customer cost trend over six months.

<Image align="center" border={true} src="https://files.readme.io/077896cef993d0f6e6c13136a37e318fb172b22c8113041def8c6be060d2a5af-e21.png" className="border" />

**Step 3: Review the Detailed Summary table**

Scroll down to the **Detailed Summary** table. This table shows the following columns for each row: Account Master, Cloud Provider, Tenant, Cloud Account, Application, Total Cost, Total Revenue, Cost % of Revenue, Total Profit, Cost Per Customer, Cost Per User, and Cost Per Transaction.

<Image align="center" border={true} src="https://files.readme.io/8a3f55ff4b232d57ef027a26d7382589b4a788157a726e1bc8fe933256318ac8-e22.png" className="border" />

### Portfolio View

The Portfolio View breaks down unit economics by portfolio (tenant), allowing you to compare efficiency across groups of accounts.

**Step 1: Switch to Portfolio view**

Click the **blue tile** in the top-left corner of the screen and select **Portfolio**.

<Image align="center" border={true} src="https://files.readme.io/5d1f94551e1c5789a6b4a3963fc5a2d4e9e3e4d2c6d91f077363c31cd4497a45-e23.png" className="border" />

**Step 2: Review the KPI summary blocks**

View the five KPI blocks — **Total Cost**, **Cost Per Revenue**, **Cost Per Customer**, **Cost Per Transaction**, and **Cost Per User** — which now reflect aggregated values across all portfolios.

<Image align="center" border={true} src="https://files.readme.io/0471de93fa760f8ef1649ee8ca32e32d82341d937d1ce3914f17540267cb6756-e24.png" className="border" />

**Step 3: Analyze the Cost % of Revenue By Account Master graph**

This graph shows the revenue cost percentage broken down by account master, enabling comparison across account groupings.

<Image align="center" border={true} src="https://files.readme.io/581ad5ae863d4520dacbf09b186158ae53e54d84f969e998a5005d50b1c260df-e25.png" className="border" />

**Step 4: Analyze the Cost % of Revenue By Top 10 Portfolios graph**

This graph displays cost efficiency for your top 10 tenants. Use the toggle within the graph to switch between three metrics: **Cost % of Revenue**, **Cost Per Transaction**, and **Cost Per User**.

<Image align="center" border={true} src="https://files.readme.io/011f8f112d0ea96f5516860af1821d711aceaab393eff21c58919b25bb5dd6d1-e26.png" className="border" />

**Step 5: Review the Portfolio Detailed Summary table**

Scroll down to the **Portfolio - Detailed Summary** table. This table includes the same columns as the Summary View: Account Master, Cloud Provider, Tenant, Cloud Account, Application, Total Cost, Total Revenue, Cost % of Revenue, Total Profit, Cost Per Customer, Cost Per User, and Cost Per Transaction.

<Image align="center" border={true} src="https://files.readme.io/8a92da5269bf7dcf0b0adaad61f765ec1ac1563466f315ac4ded55522aa0c405-e27.png" className="border" />

### Application View

The Application View provides the most granular level of analysis, showing unit economics and infrastructure cost efficiency per individual application.

**Step 1: Switch to Application view**

Click the **blue tile** in the top-left corner of the screen and select **Application**.

<Image align="center" border={true} src="https://files.readme.io/d2703c2c2a6d4661aaa8b03263c5614efc6e6c86cb1263117c72ad98e7331206-e28.png" className="border" />

**Step 2: Review the extended KPI summary blocks**

The Application view includes additional KPI blocks beyond the standard five. View all nine blocks: **Total Cost**, **Cost Per Revenue**, **Cost Per Customer**, **Cost Per Transaction**, **Cost Per User**, **Cost Per Hour Compute**, **Cost Per GB Storage**, **Cost Per GB Data Transfer**, and **Users**.

<Image align="center" border={true} src="https://files.readme.io/576db861fb97d00b73d9cb6de832aa6fb00375883e1dc496e23b2a953d295d7f-e29.png" className="border" />

**Step 3: Analyze the application-level graphs**

Review the five graphs that rank applications by infrastructure and unit cost metrics:

* **Top Applications By Cost Per User**
* **Top Applications By Cost Per Transaction**
* **Top Applications By Cost Per Compute Hour**
* **Top Applications By Cost Per Storage GB**
* **Top Applications By Cost Per Data Transfer GB**

<Image align="center" border={true} src="https://files.readme.io/19f3b23b980aa16c3c50cf1d6bbb9a4da3d088fb7deef6857322240906fef973-e30.png" className="border" />

**Step 4: Identify efficiency outliers**

Scroll down to view the **Most Efficient Applications** and **Least Efficient Applications** tables. These tables surface the applications with the best and worst cost-to-revenue ratios, helping you prioritize optimization efforts.

<Image align="center" border={true} src="https://files.readme.io/afeeb77002cdc6c40e3594055587dbbf44e6c7b0654d143b4d4a632d830b814c-e31.png" className="border" />

**Step 5: Review the Application Detailed Summary table**

The **Application - Detailed Summary** table provides row-level data with the following columns: Account Master, Cloud Provider, Tenant, Cloud Account, Application, Total Users, Total Cost, Total Revenue, Cost % of Revenue, Cost Per Customer, Cost Per User, Cost Per Transaction, and Efficiency Rating.

<Image align="center" border={true} src="https://files.readme.io/a284765bdff0919ccd2838b630b5fb82f0a46a8e5e5a40291de787c185a10222-e32.png" className="border" />

### Using Graph Controls

For any graph across all three views, you can use these controls:

* **Focus Mode**: Click the **Focus Mode icon** on a graph to expand it to a full-screen view for closer analysis.
* **Graph actions menu**: Click the **ellipsis (⋯)** icon on the right side of a graph to access additional actions such as exporting or downloading the graph.

<Image align="center" border={true} src="https://files.readme.io/9c27d6e2df799d72a78848226d9fb05e8270810b43b3e760699fd7b97346a5d7-e33.png" className="border" />

### Applying Filters

To filter the report data, click to expand the **Filters** pane. Select values in the available filter fields (such as account master, cloud provider, tenant, or date range) and the graphs and tables will update to reflect your selections.

<Image align="center" border={true} src="https://files.readme.io/532a99349440ecb228c1462d59712d2f75a6bb21c5299ed74b9de21abd8d1432-e34.png" className="border" />

## Frequently Asked Questions

### Q: Why are my Cost Per Revenue and other KPI blocks showing no data or zero?

Business metric inputs — revenue, customer count, transaction volume, and user count — must be configured for your organizational units before unit economics values will appear. If these haven't been set up, the cost values will show but the ratio metrics will be empty. Contact your Test Customer 1 administrator to configure business metric inputs for your account.

### Q: What is the difference between the Summary View, Portfolio View, and Application View?

Summary View shows organization-wide unit economics aggregated across all accounts. Portfolio View breaks this down by tenant (portfolio), allowing cross-portfolio comparison. Application View goes one level deeper, showing unit economics and infrastructure cost efficiency at the individual application level, including compute, storage, and data transfer costs.

### Q: How current is the data in this report?

Trend graphs display the past six months of data. KPI summary blocks reflect the most recent available billing period. The report does not provide real-time data — for real-time spend monitoring, use the FinOps dashboards.

### Q: What does the Efficiency Rating column in the Application Detailed Summary mean?

The Efficiency Rating reflects each application's cost-to-revenue ratio relative to other applications. Applications in the Most Efficient table have a favorable (low) cost-as-a-percentage-of-revenue, while those in the Least Efficient table have a high ratio, indicating cloud spend is disproportionate to the revenue or value they generate. [VERIFY: Confirm the exact calculation method and scale used for the Efficiency Rating column]

### Q: Can I share this report or save a filtered view?

Yes. Refer to the Reports user guides for step-by-step instructions on how to share a report and save a filtered view.

## Troubleshooting

### KPI blocks are visible but all unit economics values show zero or "N/A"

**Cause:** Business metric inputs (revenue, transaction volume, customer count, or user count) have not been configured for the organizational units.

**Solution:**

1. Confirm with your Test Customer 1 administrator whether business metrics have been set up.
2. Navigate to the relevant configuration section in Test Customer 1 to check metric input settings. [VERIFY: Confirm the exact navigation path for configuring business metric inputs]
3. Once inputs are configured, return to the report and refresh the page. KPI values should populate within the next data refresh cycle.

If the issue persists after metrics are configured, contact Test Customer 1 Support and provide your tenant name, account master name, and a screenshot of the affected KPI blocks.

### The Cost % of Revenue By Top 10 Portfolios graph is not showing all expected tenants

**Cause:** The graph surfaces only the top 10 tenants by the selected metric. Tenants outside the top 10 are excluded from this specific visualization.

**Solution:**

1. Use the **Filters** pane to narrow the scope to specific tenants you want to analyze.
2. Alternatively, use the **Portfolio - Detailed Summary** table below the graph, which shows all tenants without the top-10 limitation.

### Report data appears stale or does not reflect recent cloud activity

**Cause:** Billing data ingestion from cloud providers runs on a schedule. Recent spend may not yet be reflected.

**Solution:**

1. Check the data freshness indicator on the report (if available) to confirm the last sync timestamp. [VERIFY: Confirm whether a last-sync timestamp is visible on this report]
2. Wait for the next scheduled data refresh, typically within 24 hours of cloud provider billing updates.

If data remains stale beyond 48 hours, contact Test Customer 1 Support with your account master name, affected cloud accounts, and the date range showing missing data.

## Related Resources

* [Test Customer 1 Reports — Sharing a Report](https://docs.corestack.io/docs/share-reports)
* [Test Customer 1 Reports — Saving a View](https://docs.corestack.io/docs/save-views)
* [FinOps Cost Analytics Overview](https://docs.corestack.io/docs/cost-dashboard)
