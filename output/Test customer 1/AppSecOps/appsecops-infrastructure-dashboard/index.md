---
title: Infrastructure Dashboard
excerpt: '  This user guide helps the users learn how to access and navigate the Test Customer 1 AppSecOps Infrastructure Dashboard — a unified view of your cloud security posture across vulnerabilities, threats, and misconfigurations.'
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: AppSecOps
---
## Feature Overview

The **Infrastructure Dashboard** is a centralized security visibility hub within Test Customer 1's **AppSecOps** module that consolidates seven widgets covering security findings, resource inventory, issue trends, and geographic risk distribution across all connected cloud accounts. It is most relevant when a security team needs a high-level view of current exposure, wants to identify the most at-risk accounts or regions, or needs to navigate quickly from a summary chart into a filtered findings list for triage.

This dashboard is most valuable to **AppSecOps Admins** who manage active remediation and to **AppSecOps Readers** who monitor security posture across the organization. It is not a compliance audit report and does not replace dedicated compliance or governance dashboards — it is an operational view of the current security findings state.

<Callout icon="📘" theme="info">
  **Note:** The **Infrastructure Dashboard** is only available when your organization has the appropriate bundles enabled and your account has been assigned the appropriate roles and permissions. If the dashboard does not appear in the drop-down selector, contact your Tenant Admin to confirm bundle activation and role assignment.
</Callout>

## How It Works

Test Customer 1 ingests security findings from connected cloud accounts on a scheduled basis and enriches them with severity scores, policy metadata, and resource context.

The **Infrastructure Dashboard** consolidates these findings into seven widgets, each offering a distinct analytical view — such as trends, severity breakdowns, resource distribution, geographic spread, and a detailed findings table.

A global filter bar applies across all widgets, allowing users to scope data by tenant or cloud provider and instantly refresh all visualizations. Many widgets are interactive, enabling users to click on chart elements to navigate directly to a filtered findings view for deeper analysis.

All data reflects the most recent scheduled ingestion cycle and is not real-time.

## Prerequisites

Before you begin, ensure the following:

* **Roles and Permissions:** You have the necessary roles and permissions assigned in assigned in Test Customer 1 under the appropriate bundles.
* **Cloud Accounts:** At least one cloud account (AWS, Azure, GCP, or OCI) has been onboarded and scanned in Test Customer 1. Security issues appear only after at least one completed scan.
* **Access:** You can navigate to **AppSecOps > Dashboard > Infrastructure Dashboard** using the Test Customer 1 left navigation sidebar.

## Accessing the Infrastructure Dashboard

To open the **Infrastructure Dashboard**, navigate to **AppSecOps > Dashboard > Infrastructure Dashboard** using the steps below.

### Step 1: Open AppSecOps

Click **AppSecOps** in the Test Customer 1 left navigation panel. The **AppSecOps** module opens.

<Image align="center" caption="Test Customer 1 left navigation panel with the AppSecOps module item highlighted" src="https://files.readme.io/d95e68e57eedc1630d6213b7c015edafdbf8a4323d85956aa760f17d80a19114-image.png" />

### Step 2: Click Dashboard

In the **AppSecOps** menu, click **Dashboard**. The dashboard area opens, defaulting to the last dashboard you viewed.

<Image align="center" caption="AppSecOps navigation showing the Dashboard menu item highlighted" src="https://files.readme.io/dc359695755d545cb72b3785fcb0f6a048d5605927be73cb0ab2a3d2a0a92bb0-image.png" />

### Step 3: Open the dashboard selector

In the dashboard header bar, click the **drop-down arrow** next to the current dashboard name. The list of available dashboards appears.

<Image align="center" caption="Dashboard header bar with the drop-down arrow highlighted showing the selector is interactive" src="https://files.readme.io/0894b80ff582fdfcf5ca3ffcb300e0bf5c48224de4727164e775c26559275110-image.png" />

### Step 4: Select Infrastructure Dashboard

From the drop-down list, click **Infrastructure Dashboard**. The page loads and displays all seven widgets.

<Image align="center" caption="Drop-down list with Infrastructure Dashboard selected and the full loaded dashboard visible" src="https://files.readme.io/0479681ee5d18ab4d2f1774e5dabaa6f753c0d64142e540031d4bb182c5aa595-image.png" />

## Understanding the Dashboard Layout

The **Infrastructure Dashboard** contains seven widgets. Each presents a distinct view of your cloud infrastructure's security state. The table below describes what each widget shows. Detailed guidance for each widget is available in the linked sub-sections.

| Widget                                              | What It Shows                                                                                                                                                                   |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Infrastructure Explorers**                        | A multi-tab findings table for investigating individual vulnerabilities, threats, and misconfigurations. Supports search, filter, sort, and — for Admins — remediation actions. |
| **Open Infrastructure Issues – Trend**              | A line chart tracking the count of open vulnerabilities, threats, and misconfigurations over time, showing whether the overall security posture is improving or worsening.      |
| **Infrastructure Issues – By Severity & Account**   | A breakdown of open issues by severity level across each connected cloud account, making it easy to identify which accounts carry the highest risk.                             |
| **Infrastructure Resources – By Resource Category** | A view of how cloud resources are distributed across categories such as Compute, Storage, Network, and Identity, scoped to the monitored estate.                                |
| **Infrastructure Resources – Inventory Overview**   | A summary count of total monitored resources, broken down by cloud provider and category.                                                                                       |
| **Infrastructure Resources & Issues – Flow**        | A flow diagram linking resource categories to their associated open issues, highlighting which resource types are generating the most findings.                                 |
| **Infrastructure Issues – By Region**               | A geographic or tabular view of open issues grouped by cloud region, helping teams identify whether specific regions carry elevated risk.                                       |

## Using the Global Filters

The global filter bar at the top of the **Infrastructure Dashboard** applies to all seven widgets simultaneously. It includes a **Tenant** selector and supports custom attribute filters such as **Provider**. Changing either filter instantly refreshes the entire dashboard to show data for the selected scope.

### Switching the Tenant view

Click the current tenant name in the global filter bar and select a tenant from the list. All widgets refresh to display data for the selected tenant..

<Image align="center" caption="Infrastructure Dashboard global filter bar with the Tenant selector highlighted and the tenant list expanded" src="https://files.readme.io/e0a720545d9a871af8afab257e01239038607ec133d14053c69d72e234760236-image.png" />

### Adding a custom filter

1. In the global filter bar, click **ADD+**. The filter attribute drop-down appears.

<Image align="center" caption="Global filter bar with the ADD+ button highlighted to add a new filter condition" src="https://files.readme.io/abd555dadc9d1fd7dbbd6b3ba3b38c8c1e0525c45f4ee2dd24b310bb48b12bee-image.png" />

2. Select a filter attribute from the drop-down — for example, **Provider** to scope the dashboard to a specific cloud provider.

<Image align="center" caption="Filter attribute drop-down with Provider selected as the filter type" src="https://files.readme.io/7445cde0a1d076e88e67612af131c9452266a363251749d338f364221da684ef-image.png" />

3. Click the value drop-down for the selected attribute and choose one or more values from the list.

<Image align="center" caption="Provider filter value drop-down expanded showing cloud provider options to select" src="https://files.readme.io/609afcd5a281c9875a3d6283d7b55811da80432794e06bed0bb0d5fa2cffa547-image.png" />

4. Click **Ok**. All widgets update immediately to reflect the filtered scope.

<Image align="center" caption="Global filter bar with the Ok button highlighted to confirm the filter selection" src="https://files.readme.io/3bd3842d2c612c674ac30cec5ac25cecdde0d32e6db5319f4bda731f1338e03d-image.png" />

To remove a custom filter, click the **×** next to it in the filter bar. The **Tenant** selector remains active and must be changed separately.

## Frequently Asked Questions

### Q: The Infrastructure Dashboard doesn't appear in my drop-down list. What should I check first?

The **Infrastructure Dashboard** is only available to users with the **AppSecOps Reader** or **AppSecOps Admin** role in a tenant that has the **Graphion** or **Graphion+** bundle enabled. Ask your Tenant Admin to confirm both conditions. After your role is assigned or the bundle is activated, log out and back in to refresh your session, then return to **AppSecOps > Dashboard** and open the drop-down selector.

### Q: The global filter is set to a specific provider, but some widgets still show data from other providers. Why?

If a widget appears to be ignoring the global filter, it may be rendering cached data. Refresh the page to force all widgets to re-evaluate the active filter. If the discrepancy persists after a refresh, contact Test Customer 1 support with your tenant ID and the widget name.

### Q: How current is the data shown on the dashboard?

The Infrastructure Dashboard reflects the most recent scheduled security ingestion cycle — it is not a live stream. To check when data was last refreshed for each connected account, navigate to **AppSecOps > Settings** and review the last scan timestamp per account.

### Q: I clicked a chart segment to drill into findings, but the explorer tab opened with no data. Why?

Clicking a chart segment pre-applies a filter to the findings tab. If that filter matches no ingested records — for example, a severity level with no current findings for the selected account — the table will be empty. Open the filter panel in the widget and check which filter was pre-applied. Remove it to confirm whether unfiltered data is present.

### Q: Can I view data from multiple tenants on the same dashboard view?

No. The Infrastructure Dashboard is scoped to one tenant at a time via the global **Tenant** selector. To compare data across tenants, switch the **Tenant** filter and note the key metrics for each individually. Cross-tenant consolidated views are not available on this dashboard.

## Troubleshooting

### Infrastructure Dashboard does not appear in the drop-down selector.

**Cause:** The **Graphion** or **Graphion+** bundle is not enabled for the tenant, or the user account does not have an **AppSecOps** role assigned.

**Solution:**

1. Ask your Tenant Admin to confirm that the appropriate bundle is active for your organization.
2. Ask your Tenant Admin to confirm your account has been assigned the appropriate roles and permissions. 
3. Log out of Test Customer 1 and log back in to refresh your session permissions.
4. Navigate to **AppSecOps > Dashboard** and open the drop-down selector again.

If the dashboard is still not listed, contact Test Customer 1 support with your tenant ID, your user email address, and the bundle name shown in your account settings.

### All widgets on the dashboard show empty data.

**Cause:** No connected cloud accounts have completed a successful security scan, or the active global filter is scoped to a provider or account with no ingested findings.

**Solution:**

1. Check the global filter bar. If a custom filter is active, remove it and confirm whether data appears in the unfiltered view.
2. If the unfiltered view is also empty, navigate to **AppSecOps > Settings** and confirm that at least one cloud account is connected and shows a completed scan with a recent timestamp.
3. If a scan was completed recently but no data is visible, log out and back in, then return to the dashboard.

If widgets remain empty after confirming a completed scan and removing all custom filters, contact Test Customer 1 support with your tenant ID, the names of the cloud accounts you expected data from, and the timestamp of the last successful scan.

<br />

<br />
