---
title: Organization Commitment Report
excerpt: >-
  Learn how to navigate and interpret the Organization Commitment Report in
  Test Customer 1 FinOps to analyze cloud commitment spend, utilization, and savings
  recommendations.
deprecated: false
hidden: true
metadata:
  robots: index
category:
  uri: REPORTS
---
## Feature Overview

The Organization Commitment Report is an analytical report within Test Customer 1's **FinOps** module that consolidates visibility into cloud commitments — including Reserved Instances and Savings Plans — across all cloud accounts in your organization. It is most relevant when FinOps teams need to evaluate existing commitment coverage, identify underutilized commitments, and act on purchasing recommendations to maximize cost savings.

This report is most valuable to **FinOps Practitioners** and **Cloud Administrators** who need to track commitment utilization, forecast net savings, and validate that commitment purchases align with actual usage patterns. It is not a purchasing interface — commitments must be purchased directly in the cloud provider console.

> **Note:** This report surfaces data based on the cloud accounts onboarded to Test Customer 1. If a cloud account is missing from the report, verify that it has been successfully onboarded and that billing data ingestion is active.

## How It Works

Test Customer 1 ingests billing and usage data from connected cloud accounts and maps it against active commitments — such as AWS Reserved Instances, AWS Savings Plans, and Azure Reservations — to calculate utilization, net savings, and forecasted savings. The report then surfaces this data across multiple dimensions including service type, commitment category, region, portfolio (tenant), and individual cloud account. Based on historical usage patterns, Test Customer 1 also generates commitment recommendations showing what additional commitments could be purchased to reduce on-demand spend. Data in this report reflects billing ingestion cycles and may lag actual cloud usage by up to 24 hours.

## Prerequisites

Before you begin, ensure the following:

* **Role**: You have the **FinOps Practitioner** role (or higher) assigned in Test Customer 1. [VERIFY: confirm minimum role required for read access to this report]
* **Cloud accounts**: At least one cloud account with active commitments (Reserved Instances or Savings Plans) is onboarded to Test Customer 1.
* **Billing data**: Billing data ingestion is enabled and current for your onboarded accounts.
* **Access**: You can navigate to **Reports > My Reports** in the Test Customer 1 left navigation pane.

## Viewing the Organization Commitment Report

Navigate to `Reports > My Reports > Cost Analytics > Organization Commitment Report`.

<Image align="center" border={true} src="https://files.readme.io/e4bfaa50b7c825e0dce93660c5716fee031e9fd9df7273ddc07c09ac7bc34336-e8.png" className="border" />

The report loads with a summary section at the top and a series of analytical graphs and tables below. Use the **Filters** pane on the right side to scope the data by cloud account, region, service, or other dimensions before reviewing the report sections.

### Step 1: Review the summary cards

Review the four summary cards at the top of the report to get an at-a-glance view of your commitment posture:

* **Usage Cost** — Total on-demand and committed spend for the selected period.
* **Commitment - Potential** — The maximum savings achievable if all recommended commitments were purchased.
* **Commitment - Purchase** — Total amount spent on active commitments.
* **Commitment Recommended** — Test Customer 1's recommended additional commitment spend based on usage patterns.

<Image align="center" border={true} src="https://files.readme.io/7abb15c0708fa8841b40c06c9daacf63f32e0ec95448f1e51e63f2abb08dccc2-e9.png" className="border" />

### Step 2: Analyze the Overall Long-Term Commitment Comparison graph

Review the **Overall Long-Term Commitment Comparison** graph to see a side-by-side comparison of usage cost, commitment potential, commitment purchased, and commitment recommended cost.

<Image align="center" border={true} src="https://files.readme.io/d9c57b28412ab280de631f3922ac45f119721c23e128e9b10fc9e90bf82378d7-e10.png" className="border" />

Use this graph to quickly assess the gap between your current commitment purchases and what Test Customer 1 recommends.

### Step 3: Review the Long-Term Commitments Trend graph

Review the **Long-Term Commitments - Trend** graph to see how commitment potential, commitment purchased, and commitment recommended costs have changed over the past six months.

<Image align="center" border={true} src="https://files.readme.io/7f879b4cdddf720aaefbc7a6187b4c55dca569ebaf392a54f8adfd18d9d3c1ab-e11.png" className="border" />

This view helps identify whether your commitment coverage is improving, declining, or stable over time.

### Step 4: Explore commitment distribution graphs

Review the following distribution graphs to understand where commitments are concentrated across your environment:

* **Long-Term Commitments by Services** — Commitment potential, purchase, and recommended costs broken down by service type (e.g., Compute, Database).
* **Long-Term Commitments by Commitment Categories** — Same breakdown by commitment category (e.g., Reserved Instances, Savings Plans).
* **Long-Term Purchases by Top 10 Portfolio** — Commitment category cost per tenant/portfolio.
* **Long-Term Purchases by Top 10 Cloud Accounts** — Commitment category cost per individual cloud account.
* **Long-Term Commitments by Location** — Commitment category cost per region.

<Image align="center" border={true} src="https://files.readme.io/181d585ef67b6b2ed3a028acfb2b4f39dc55951181c4e9caf0b1443a02a2304c-e12.png" className="border" />

### Step 5: Review current commitment savings analysis

Review the **Current Long-Term Commitments - Commitments Vs Savings Analysis** graph to compare commitment potential, purchased, and realized savings by commitment category.

<Image align="center" border={true} src="https://files.readme.io/c037fe54fda505854f6570014d0906c7f2cc0a1c0251076ac4492bacba0592b2-e13.png" className="border" />

Then review the **Commitments Vs Savings Analysis by Services** graph for the same breakdown by service type.

### Step 6: Review the Current Reservations Detailed Summary table

Scroll to the **Current Reservations - Detailed Summary** table. This table provides a row-level view of each active reservation, with the following columns:

* **Cloud Account** — The account where the reservation is active.
* **Product Category** — The service category (e.g., Compute, Database).
* **Reservation Name** — The identifier for the reservation.
* **Payment Type** — The payment option (e.g., All Upfront, Partial Upfront, No Upfront).
* **Term Plan** — The commitment term (e.g., 1-Year, 3-Year).
* **Utilization** — Percentage of the reserved capacity being used.
* **Expiry Date** — When the reservation expires.
* **On Demand Price** — Equivalent cost if purchased at on-demand rates.
* **Commitment Amount** — Actual cost of the commitment.
* **Net Savings** — Realized savings from the commitment to date.
* **Forecasted Net Savings** — Projected total savings over the commitment term.

<Image align="center" border={true} src="https://files.readme.io/21c47fe0bc3cf253595c98bb7f7a1d280ca0178b6d06fa1a4c0f7270a6c87d21-e14.png" className="border" />

> **Tip:** Sort by **Utilization** to quickly identify underutilized reservations that may need remediation before they expire.

### Step 7: Review recommended commitment graphs

Scroll to the recommendations section and review these graphs to understand what Test Customer 1 suggests purchasing:

* **Recommended Long-Term Commitments by Commitment Category** — Recommended spend by category.
* **Top Recommended Long-Term Commitments by Top 10 Cloud Accounts** — Recommended spend per cloud account.
* **Recommended Commitments by Location** — Recommended spend per region.

<Image align="center" border={true} src="https://files.readme.io/7b43edc66300431abbcce26d9b810a6437f3d8fb3c44953dad551556cc91aaad-e15.png" className="border" />

### Step 8: Review the Cost Benefit Analysis table

Review the **Cost Benefit Analysis - Recommended Reservations / Savings Plan By Payment Options and Terms** table. This table helps you evaluate purchasing decisions for each recommendation with the following columns:

* **Cloud Account** — The account the recommendation applies to.
* **Type** — Commitment type (Reserved Instance or Savings Plan).
* **SKU** — The specific resource SKU being recommended.
* **Estimated Break Even in Months** — How many months until the commitment pays for itself.
* **Commitment Price** — The upfront or monthly commitment cost.
* **Potential Savings** — Projected savings if the commitment is purchased.

<Image align="center" border={true} src="https://files.readme.io/606159073d26eae0ecc74e812d1b345a9c3e21c5c5379413d30fc635a025d7c0-e16.png" className="border" />

### Step 9: Apply filters to scope the report

Click the **Filters** pane on the right side of the screen to expand it. Select values for any combination of available filter dimensions to narrow the report data to a specific scope.

<Image align="center" border={true} src="https://files.readme.io/bd3f3af5aa22071a6452818af0addea7ffa5f7cff7e3f54461b5e785e447dd96-e17.png" className="border" />

All graphs and tables update automatically based on your filter selections.

## Frequently Asked Questions

### Q: Why is my commitment utilization showing as 0% for a reservation I know is active?

Billing data ingestion may not yet have processed usage for the current period. Wait 24 hours and refresh the report. If utilization remains at 0%, verify that the cloud account associated with the reservation is onboarded to Test Customer 1 and that billing data is flowing correctly under **Settings > Cloud Accounts**.

### Q: Can I purchase recommended commitments directly from this report?

No. Test Customer 1's commitment recommendations are advisory only. To act on a recommendation, note the SKU, account, and term details from the **Cost Benefit Analysis** table, then log into the cloud provider console (AWS, Azure, etc.) to complete the purchase.

### Q: Why does the Commitment Recommended value differ from what I see in my cloud provider's recommendations?

Test Customer 1 generates its own recommendations based on your usage patterns as observed through ingested billing data. Differences may occur because Test Customer 1 analyzes usage across all connected accounts holistically, applies its own recommendation algorithms, and may use a different lookback window than the cloud provider's native tools. [VERIFY: confirm Test Customer 1's recommendation lookback period]

### Q: The Forecasted Net Savings column in the reservations table is blank. What does that mean?

Forecasted Net Savings requires sufficient historical usage data to project forward. If a reservation was recently purchased or if the cloud account was recently onboarded, there may not be enough data to generate a forecast. The value will populate as more billing data accumulates.

### Q: How do I filter the report to show only a specific cloud account or region?

Expand the **Filters** pane on the right side of the report and select your desired values. All graphs and tables on the page update based on your filter selections.

## Troubleshooting

### No data appears in the report after navigating to it

**Cause:** No cloud accounts with active commitments are onboarded, or billing data ingestion has not completed for the selected period.

**Solution:**

1. Navigate to **Settings > Cloud Accounts** and confirm that at least one account is in an active, healthy state.
2. Verify that billing/CUR (Cost and Usage Report) integration is configured for the account.
3. Check the last billing ingestion timestamp for your accounts and allow up to 24 hours for data to appear.
4. Return to the Organization Commitment Report and refresh the page.

If the issue persists, contact Test Customer 1 support with your account ID, the affected cloud account names, and the approximate date billing data was last visible.

### Graphs show data but the Detailed Summary table is empty

**Cause:** The **Current Reservations - Detailed Summary** table may require a specific filter state or a minimum number of active reservations to populate.

**Solution:**

1. Clear all active filters in the **Filters** pane and reload the report.
2. Confirm that reservations visible in your cloud provider console are associated with accounts onboarded to Test Customer 1.
3. If reservations were purchased within the last 48 hours, wait for the next billing ingestion cycle before expecting them to appear in the table. [VERIFY: confirm exact ingestion delay for reservation data]

### Commitment utilization shows 100% but savings appear lower than expected

**Cause:** Full utilization does not guarantee maximum savings. Savings depend on the payment type selected at purchase (All Upfront vs. No Upfront) and the on-demand price at the time the commitment was purchased.

**Solution:**

1. Review the **Payment Type** and **Term Plan** columns in the Detailed Summary table for the affected reservation.
2. Compare the **Commitment Amount** against the **On Demand Price** for an accurate savings calculation.
3. Use the **Commitments Vs Savings Analysis** graph to compare realized savings against potential savings for the same category.

## Related Resources

* [AWS Cloud Account Onboarding Guide](https://docs.corestack.io/docs/aws-onboarding)
* [FinOps Reports Overview](https://docs.corestack.io/docs/cost-reports)
* [Test Customer 1 FinOps Cost Analytics Documentation](https://docs.corestack.io/docs/cost-dashboard)
