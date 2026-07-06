---
title: 'Infrastructure Resources: By Resource Category'
excerpt: '  This user guide provides users with step-by-step instructions to monitor, filter, and analyze resource changes in Test Customer 1''s Infrastructure Dashboard.'
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: AppSecOps
---
## Feature Overview

The **Resource Changes Over Time** view is a multi-view dashboard within Test Customer 1's **AppSecOps** module that tracks how cloud resources have changed — added, modified, or deleted — across categories such as Compute, Databases, Network, Storage, Identity, and more. This view is most useful for identifying configuration drift, investigating unexpected resource additions or deletions, and correlating infrastructure changes with security findings over a 30-day window.

This view is most valuable to DevOps Engineers investigating configuration changes and Security Analysts who need to correlate resource-level changes with vulnerabilities or compliance gaps. It surfaces historical change data captured during scheduled scans and is not intended as a real-time drift detection tool.

<Callout icon="📘" theme="info">
  **Note:** The **Infrastructure Resources: By Resource Category** widget is visible only if your organization has the appropriate product bundle and you have been assigned the appropriate roles and permissions. If the widget does not appear on the **Infrastructure Dashboard**, contact your Tenant Admin to confirm bundle activation and role assignment.
</Callout>

<br />

## How It Works

Test Customer 1 scans onboarded cloud accounts on a scheduled basis and records the state of each resource at the time of each scan. The Resource Changes Over Time view compares resource states across scan timestamps and surfaces additions, modifications, deletions, and unchanged resources in a stacked bar chart grouped by resource category. From the category overview chart, users can navigate into a specific category to see how change types break down over time, then go further into a detailed table listing every individual resource that changed. The dashboard retains data upto 90 days.

<br />

## Prerequisites

Before getting started, ensure the following:

* **Roles and Permissions:** You have the necessary roles and permissions assigned in assigned in Test Customer 1 under the appropriate bundles.
* **Cloud Accounts:** At least one cloud account (AWS, Azure, GCP, or OCI) has been onboarded and scanned in Test Customer 1. Security issues appear only after at least one completed scan.
* **Access:** You can navigate to AppSecOps > Dashboard > Infrastructure Dashboard using the Test Customer 1 left navigation sidebar.

<br />

## Using the Infrastructure Dashboard: Resource Changes Over Time

### Step 1: Access the Infrastructure Dashboard

INavigate to **AppSecOps > Dashboard > Infrastructure Dashboard** using the left navigation sidebar, then select **Infrastructure Dashboard** from the dashboard dropdown at the top of the page.

<Image align="center" caption="Select Infrastructure Dashboard from the dropdown at the top of the page" src="https://files.readme.io/1b11d53a2644fc154068ae7a82826b6d1f4699885f02f03bb79412ab1d8f4351-image.png" />

Once the Infrastructure Dashboard loads, scroll down to locate the **Infrastructure Resources – By Resource Category** widget. The stacked bar chart displays how infrastructure resource counts have changed over time, grouped by resource category. Each bar on the X-axis represents a scan date, and the Y-axis shows the resource count.

<Image align="center" caption="stacked bar chart grouped by resource category" src="https://files.readme.io/551e9ca4a8ab4bee7464fa3288e6e8ca7b36d170fe42a527881986e3ea714767-image.png" />

<br />

### Step 2: View Resource Totals by Category

Hover over any bar in the chart. A tooltip appears showing the scan date, the total resource count, and a breakdown by resource category (such as Analytics, Compute, Databases, Identity, Network, Storage, and more).

<Image align="center" caption="Hovering over a bar shows the total resource count and a per-category breakdown for that scan date" src="https://files.readme.io/f993ec4c5def6f80f5f684567cdba7baa33413cb7788905cf7153618ffe6937a-image.png" />

<br />

### Step 3: Explore Resources Within a Category

Click on any bar in the chart. A menu appears listing all available resource categories. Select a category (for example, Compute) to open the resource change chart for that category.

<Image align="center" caption="Clicking a bar opens a dropdown to select a resource category" src="https://files.readme.io/176fdb011e0e0bb420da139a3f5fe728f41f1e324b6deaa63d85118a4a431981-image.png" />

<br />

After selecting a category, the view changes to a chart titled **[Category] – Resource Changes By Change Type**, showing how resources in that category changed over time, broken down by change type: New, Unchanged, Modified, and Deleted.

<Image align="center" caption="Change Type chart shows New, Unchanged, Modified, and Deleted resources for the selected category" src="https://files.readme.io/f63f8026ecefefdcafdd680081425ece15734c6c05cea910f059668b585f79b4-image.png" />

<br />

### Step 4: View the Change Type Breakdown

Hover over any bar in the change type chart to see the breakdown of resource changes for that scan date. The tooltip shows the total resource count and the count for each change type: New, Unchanged, Modified, and Deleted.

<Image align="center" caption="Hovering over a bar reveals the change type breakdown for that scan date" src="https://files.readme.io/b5fda92203b739473eb1fffa4501d51973bcbab3960fc12754630b4d53ef68f0-image.png" />

<br />

### Step 5: Open the Resource Details Table

Click on a specific bar in the change type chart. A dropdown appears with the change types: New, Unchanged, Modified, and Deleted. Select a change type to open the resource details table for that combination of category, scan date, and change type.

<Image align="center" caption="Clicking a bar opens a dropdown to select a change type" src="https://files.readme.io/4ea19576a1a2827c6c5e48c3b5a548113d02ef742944af4e185a6b8ad0b7052f-image.png" />

<br />

The resource details table lists every individual resource matching the selected criteria. For example, selecting **New** under **Compute** opens the **Compute – Resources Added Over Time** table. Users can search by Resource Category, Resource Type, Resource ID, or Resource Name using the search bar at the top of the table.

The table includes the following columns:

* **Resource Category**
* **Resource Type**
* **Resource**
* **Resource ID**
* **Resource Name**
* **Cloud Account**
* **Cloud Provider**
* **Region**
* **Added at** (or equivalent timestamp column based on the selected change type)

<Image align="center" caption="The resource details table lists all resources matching the selected category, change type, and scan date" src="https://files.readme.io/0b3665f64752c1a29b92cabc66d99b520ad175da5f32413f9488a6b53730e9b8-image.png" />

<br />

## Widget Actions

Each widget in the Infrastructure Dashboard has a set of options accessible from the widget toolbar at the top right. These options allow users to filter, expand, and take further actions on any chart.

**Filter**

Click the Filter icon in the widget toolbar to open or hide the filter panel. The filter panel shows any active filters and lets you add custom filters.

* **To add a filter:** Click **ADD+**, select the filter type from the dropdown, then select the values to filter by.
* **To remove a filter:** Click the filter chip to deselect it or clear it from the panel.
* **To hide the filter panel:** Click the Filter icon again.

<Image align="center" caption="Click the Filter icon in the widget toolbar to open the filter panel" src="https://files.readme.io/fb56b5e158adfdf0eccda4cf28b8cd8d7c7b1214b5aa379865708b1f91891de2-image.png" />

<br />

**Expand View**

Click the Expand View icon in the widget toolbar to open the widget in full-screen mode. This is useful for reading dense charts with many data points. Click the icon again to return to the standard dashboard view.

<Image align="center" caption="Expanded view shows the chart full-screen with active filters visible above" src="https://files.readme.io/d8560c442948ee228e7f25ecab4103f275640e66eacfca3718fed510bc435f0d-image.png" />

<br />

**Actions**

Click the ellipsis icon in the widget toolbar to open the Actions menu. The following actions are available:

* **Export config:** Export the current widget configuration.
* **Swap Axis:** Switch the X and Y axes on the chart for an alternative view of the data.
* **Subscribe:** Set up a subscription for automated delivery of this widget's data.
* **Download as CSV:** Download the chart data as a CSV file.
* **Download as PNG:** Save the current chart as a PNG image.

<Image align="center" caption="The Actions menu provides options to export, swap axes, subscribe, or download the widget data" src="https://files.readme.io/858b40f235af79e3ae2ac17840524da466afb740dec75e7fc8a68e188dad2a48-image.png" />

<br />

## Frequently Asked Questions

### Q: Why does the chart show no data for some scan dates?

If a scan did not complete successfully for a given date, that timestamp may be missing or show zero resources. Check with the administrator to confirm whether scheduled scans are running. If scans are failing, verify that the cloud account credentials are valid and that Test Customer 1 has the required read permissions.

### Q: How far back does this view show data?

The view retains data for the most recent 30 days. Changes older than 30 days are not displayed. For data beyond this window for compliance or audit purposes, contact the Test Customer 1 administrator to discuss available options.

### Q: What does "Unchanged" mean in the change type chart?

Unchanged resources are those that existed in both the previous scan and the current scan with no detectable configuration differences. They are included to provide the full picture of the resource inventory at each point in time, not just the resources that changed.

### Q: Can I see changes for a specific cloud account only?

Yes. Use the Filter option in the widget toolbar to apply a filter by Cloud Account. The chart and all subsequent views will reflect only the selected accounts.

### Q: I cannot click into a bar segment — nothing happens. What's wrong?

Click targets are the coloured bar segments themselves, not the chart background. If a segment is very narrow (few resources in that category), try using the Expand View option to enlarge the chart first.

<br />

## Troubleshooting

### The Infrastructure Dashboard is not visible in the navigation

**Cause:** The user account may not have AppSecOps module access, or the module may not be enabled for the organization.

**Solution:**

1. Confirm with your Test Customer 1 administrator that the account has access to the appropriate bundle.
2. Ask the administrator to verify that the appropriate module is enabled for the organization.
3. Log out and back in to refresh the session after any access changes.
4. If the module is enabled and access is confirmed but the navigation item is still missing, contact Test Customer 1 support with the account ID and current assigned role.

### The Resource Changes Over Time chart shows no data

**Cause:** The most common causes are: (1) fewer than two scans have completed so there is no change comparison data, or (2) no cloud accounts are onboarded.

**Solution:**

1. Confirm that at least two scans have completed successfully for the connected cloud accounts.
2. If accounts are not yet onboarded, follow the account onboarding guide to connect cloud accounts to Test Customer 1.
3. If scans have completed and data is still missing, check whether active filters are excluding all accounts. Clear all filters and reload the dashboard.
4. If the issue persists, contact Test Customer 1 support and include the account ID, cloud provider, and the approximate scan dates expected.
