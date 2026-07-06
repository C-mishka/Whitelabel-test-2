---
title: Infrastructure Resources - Inventory Overview
excerpt: '  This user guide provides step-by-step instructions to explore cloud resource vulnerabilities using the Infrastructure Resources: Inventory Overview in Test Customer 1 AppSecOps.'
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: AppSecOps
---
## Feature Overview

The **Infrastructure Resources - Inventory Overview** chart is an interactive treemap within Test Customer 1's **AppSecOps** module that displays cloud resource inventory organized by category, resource type, and security issues — including vulnerabilities, misconfigurations, and threats. It is most relevant when users need to understand the distribution and magnitude of security issues across their cloud estate, prioritize investigation by resource type, or navigate directly to affected resources for remediation.

This feature is most valuable to **Security Analysts** conducting security reviews and **Cloud Infrastructure Engineers** assessing resource exposure. It is not a real-time alerting tool and does not perform automated remediation — it provides a visual entry point into security issues captured during scheduled scans.

<Callout icon="📘" theme="info">
  **Note:** The **Infrastructure Resources - Inventory Overview** widget is only visible if your organization has the appropriate product bundle and you have been assigned the appropriate roles and permissions. If the widget does not appear on the **Infrastructure Dashboard**, contact your Tenant Admin to confirm bundle activation and role assignment.
</Callout>

## How It Works

Test Customer 1 scans connected cloud accounts on a scheduled basis and records security issues — vulnerabilities, misconfigurations, and threats — against each discovered resource. The Infrastructure Resources: Inventory Overview chart surfaces these issues as a series of progressively focused treemap views, starting from resource categories and narrowing down to specific issue types.

Each tile in the treemap is sized proportionally to the number of resources it represents, making it easy to identify where the highest concentration of security issues exists. Selecting a tile at any level narrows the view to the next level of detail, culminating in the **Infrastructure Misconfigurations – Explorer** (or the relevant explorer for the selected issue type), where individual security issues can be reviewed and investigated in depth.

<br />

## Prerequisites

Before you begin, ensure the following:

* **Roles and Permissions:** You have the necessary roles and permissions assigned in assigned in Test Customer 1 under the appropriate bundles.
* **Cloud Accounts:** At least one cloud account (AWS, Azure, GCP, or OCI) has been onboarded and scanned in Test Customer 1. Security issues appear only after at least one completed scan.
* **Access:** You can navigate to **AppSecOps > Dashboard > Infrastructure Dashboard** using the Test Customer 1 left navigation sidebar.

<br />

## Using the Infrastructure Resources: Inventory Overview Chart

### Step 1: Access the Infrastructure Dashboard

Navigate to AppSecOps > Dashboard using the left navigation sidebar. On the dashboard page, select Infrastructure Dashboard from the dropdown at the top of the page. The Infrastructure Dashboard loads and the Infrastructure Resources: Inventory Overview chart is visible on the page.

<Image align="center" caption="Select Infrastructure Dashboard from the dashboard dropdown." src="https://files.readme.io/e5623e8c44da07b5c6f888d13339b1e7eeb028e9ffee403a3735386335b7e8cd-image.png" />

<br />

Scroll down to the **Infrastructure Resources: Inventory Overview** chart. The treemap displays all cloud resources grouped by resource category and cloud provider — for example, AWS / General, AWS / Storage, AWS / Identity, OCI / Networking. Each tile is sized proportionally to the number of resources in that group.

<Image align="center" caption="The Infrastructure Resources: Inventory Overview chart groups cloud resources by category and cloud provider." src="https://files.readme.io/2dad04986f0a61235672d8d556dae0fb32685715b298d739a5d205db6328cfc8-image.png" />

<br />

### Step 2: View a Resource Category's Security Summary

Hover over any tile to see a tooltip showing the resource category, the number of affected resources, and counts for **Vulnerabilities**, **Threats**, and **Misconfigurations** for that category.

<Image align="center" caption="Hovering over a tile reveals the security summary for that resource category." src="https://files.readme.io/7e6df89da0d790ef86ed097af44391d67a835b4af35fb939d7fb790071634f49-image.png" />

### Step 3: Explore Resources Within a Category

Select a category tile to move to the resource type view. The chart refreshes to display tiles for each resource type within the selected category. A breadcrumb at the top shows the current path — for example, AWS / Compute – By Resource Type — and a back arrow lets users return to the previous view.

<Image align="center" caption="Selecting a category tile loads a view of all resource types within that category." src="https://files.readme.io/8234c4e5283cb75236e68f1f2bed031e300904ab5c54b8dd2f112af02f8b59b2-image.png" />

<br />

### Step 4: View a Resource Type's Security Summary

Hover over any resource type tile to see a tooltip showing the resource type, the number of affected resources, and counts for **Vulnerabilities**, **Threats**, and **Misconfigurations** for that resource type.

<Image align="center" caption="Hovering over a resource type tile shows the security breakdown for that type." src="https://files.readme.io/0adcfb3085e8ca9af6cb83bd3f3e318d38a797e619e03fe82a07c52e0475ce98-image.png" />

<br />

### Step 5: View Security Issues by Type

Select a resource type tile to move to the issue type view. The chart displays tiles for each issue type — Misconfigurations, Vulnerabilities, and Threats — sized by the number of issues in each category. Hover over a tile to see a tooltip showing the issue type and total issue count.

<Image align="center" caption="Selecting a resource type tile shows security issues broken down by type." src="https://files.readme.io/d1df232a1256b4021497056f35b457e256039189c02ca166d5e5d4a7052cf0f0-image.png" />

<br />

### Step 6: Open the Security Issues Explorer

Select an issue type tile to navigate to the relevant explorer. For example, selecting **Misconfigurations** opens the **Infrastructure Misconfigurations – Explorer** with filters pre-applied based on the resource category and resource type selected.

The Explorer displays a full table of individual security issues with the following columns: Policy Name, Policy Description, Severity, Recommendation, Resource Category, Resource Type, Resource, Resource ID, Resource Name, Cloud Provider, Cloud Account, Region/Location, Resource Group, and Source.

### Step 7: Review a Security Issue in Detail

In the Explorer table, locate the security issue to investigate. Select **View Details** under the Actions column for that row. The policy detail page opens, showing the policy definition, severity, cloud account, policy description, recommendation, and remediation steps.

<Image align="center" caption="Select View Details in the Actions column to open the full security issue details." src="https://files.readme.io/1200c9629ed093e612e8f5733b5a1fa9f24d9c4e7ae4b82caffa9150785d5790-image.png" />

For full guidance on navigating the explorers, reviewing finding details, and taking remediation actions, see the [Infrastructure Explorers user guide](https://docs.corestack.io/v6.0/docs/infrastructure-explorers)

<br />

## Widget Actions

### Apply Filters

Select the **Filter** icon at the top right of the chart to open the filter panel. The active filters are shown — for example, **Tenant is [tenant name]**. Select **ADD+** to add a custom filter condition, then select the filter type and value from the dropdown that appears.

### Expand the Chart View

Select the **Expand View** icon at the top right of the chart to open the treemap in a full-screen view. A tooltip indicates: "Some data may be hidden due to limited size. Click to expand and view complete details." Select the icon again to return to the standard view.

### Use the Actions Menu

Select the **ellipsis icon (⋮)** at the top right of the chart to open the actions menu. The available actions are:

* **Export config** — export the chart configuration
* **Swap Axis** — swap the chart axes
* **Subscribe** — subscribe to chart updates
* **Download as CSV** — download the chart data as a CSV file
* **Download as PNG** — download a screenshot of the chart

<br />

## Frequently Asked Questions

### Q: Why does the chart show no data after navigating to the Infrastructure Dashboard?

If no tiles appear in the chart, there are two likely causes: no cloud accounts have been onboarded, or no completed security scans have run against the connected accounts. If scans have completed but the chart is still empty, check whether any active filters are excluding all results — clear all filters and reload the dashboard.

### Q: What is the difference between Vulnerabilities, Misconfigurations, and Threats?

**Vulnerabilities** refer to known CVEs or software weaknesses detected on resources. **Misconfigurations** are infrastructure or service configuration settings that deviate from security best practices. **Threats** represent active or detected threat indicators associated with a resource. Each issue type navigates to its own explorer view.

### Q: Do the filters applied in the chart carry over to the Explorer?

Yes. When users select an issue type tile to open the Explorer, the resource category and resource type selected during chart navigation are applied as filters automatically. Additional filters can be added or modified within the Explorer.

### Q: How current is the data shown in the chart?

The chart reflects results from the most recent completed security scan for each connected account. It is not a real-time view — data updates after each scheduled scan cycle completes. If data appears outdated, confirm that recent scans have completed successfully.

### Q: A tile is visible but selecting it does not navigate to the next view. What should I check?

Confirm that the tile has a non-zero resource count — tiles for empty categories may display but are not navigable. If the tile has a count and selecting it still does not progress to the next view, refresh the page, navigate back to the chart, and try again.

<br />

## Troubleshooting

### The Infrastructure Dashboard or chart is not visible

**Cause:** The user role may not include AppSecOps permissions, or the AppSecOps module may not be enabled for the organization.

**Solution:**

1. Confirm with a Test Customer 1 administrator if you have the necessary roles and permissions assigned under the appropriate bundles.
2. Ask the administrator to verify that the AppSecOps module is enabled for the organization.
3. Log out and back in to refresh the session after any role changes.
4. If the module is enabled and the role is correct but the chart remains invisible, contact Test Customer 1 support with the account ID and the role currently assigned to the user.

### The Explorer opens with no results after selecting an issue type tile

**Cause:** The filters carried forward from the chart may be too specific, or the most recent scan may not have recorded security issues for the selected resource type and issue type combination.

**Solution:**

1. In the Explorer, open the filter panel and review the active filter conditions. Remove or broaden any filters that may be excluding results.
2. Confirm that a scan has completed recently for the cloud account that contains the selected resource type.
3. If security issues are expected but remain absent after clearing all filters, contact Test Customer 1 support with the account ID, the resource type selected, the issue type selected, and the approximate timestamp of the most recent scan.
