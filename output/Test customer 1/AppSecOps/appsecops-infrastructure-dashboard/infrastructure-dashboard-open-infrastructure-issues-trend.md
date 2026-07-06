---
title: Open Infrastructure Issues – Trend
excerpt: '  This user guide helps the users learn how to use the Open Infrastructure Issues – Trend widget in Test Customer 1 AppSecOps to monitor and investigate vulnerabilities, threats, and misconfigurations over time.'
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: AppSecOps
---
## Feature Overview

The **Open Infrastructure Issues – Trend** widget is a line chart within Test Customer 1's **AppSecOps** module that displays the count of open vulnerabilities, threats, and misconfigurations on your infrastructure over a selected time period. It is most relevant when you need to understand whether your security posture is improving, degrading, or staying flat across issue types.

This widget is most valuable to **AppSecOps Readers** who need to track issue trends at a glance and to **AppSecOps Admins** who need to investigate and act on those issues. It is not a real-time alert feed — it shows snapshot counts taken at each point in the selected time range.

<Callout icon="📘" theme="info">
  **Note:** **The Open Infrastructure Issues – Trend** widget is only visible if your organization has the appropriate product bundle and you have been assigned the appropriate roles and permissions. If the widget does not appear on the Infrastructure Dashboard, contact your Tenant Admin to confirm bundle activation and role assignment.
</Callout>

## How It Works

When Test Customer 1 ingests security data for your connected cloud accounts, it records a snapshot count of open vulnerabilities, threats, and misconfigurations at each point in time. The **Open Infrastructure Issues – Trend** widget plots these counts as three separate lines on a single chart — **Vulnerabilities** (orange), **Threats** (red), and **Misconfigurations** (yellow) — so you can see how each category moves independently over the selected period.

When you hover over a data point, a tooltip shows the issue category, the count, and the date of that snapshot. When you click a data point, a right-side explorer panel opens pre-filtered to that issue type for that date, letting you inspect the individual issues that made up the count. The chart data reflects the granularity and time range you select and is updated on a scheduled ingestion cycle, not in real time.

## Prerequisites

Before you begin, ensure the following:

* **Roles and Permissions:** You have the necessary roles and permissions assigned in Test Customer 1 under the appropriate bundles.
* **Cloud Accounts:** At least one cloud account (AWS, Azure, GCP, or OCI) has been onboarded and scanned in Test Customer 1. Security issues appear only after at least one completed scan.
* **Access:** You can navigate to AppSecOps > Dashboard > Infrastructure Dashboard using the Test Customer 1 left navigation sidebar.

## Using the Open Infrastructure Issues – Trend Widget

Navigate to AppSecOps > Dashboard > Infrastructure Dashboard. The Infrastructure Dashboard loads and the **Open Infrastructure Issues – Trend** line chart is displayed, showing three series (Vulnerabilities, Threats, Misconfigurations) plotted against the default time range.

<Image align="center" caption="Selecting Infrastructure Dashboard from the dashboard dropdown in AppSecOps" src="https://files.readme.io/2745a22a757a267ddb0f23596cf2d7497d23f2ec1032f9f9a5b8f9aa2e9fa76d-image.png" />

### Step 1: Read the Trend Lines

Review the three lines on the chart. The Y-axis shows the count of open issues; the X-axis shows the time period. A rising line for a given category indicates that more issues of that type were open at the end of the period than at the start; a falling line indicates remediation progress.

<Image align="center" caption="Open Infrastructure Issues – Trend widget showing three trend lines on the Infrastructure Dashboard" src="https://files.readme.io/023088a5cb3e925e7f2b23b50c96b4acd6f6b1aa72fbccee706a694eb30f699c-image.png" />

### Step 2: Hover Over a Data Point to See Snapshot Details

Move your cursor over any point on a trend line. A tooltip appears showing the issue category, the count of open issues, and the date of that snapshot.

<Image align="center" caption="Hovering over a data point reveals a tooltip showing the issue category, count, and date" src="https://files.readme.io/3eed620b7a65393752671a8899392c1dbf5db83e4901a12b891bdd2add21083e-image.png" />

### Step 3: Click a Data Point to Open the Issue Explorer

Click any data point on the chart. A right-side fly-in explorer panel opens, pre-filtered to the issue type and date you selected. The explorer that opens depends on which line you clicked:

* Clicking a **Vulnerabilities** data point opens the **Infrastructural Vulnerabilities – Explorer**.
* Clicking a **Threats** data point opens the **Infrastructure Threats – Explorer**.
* Clicking a **Misconfigurations** data point opens the **Infrastructure Misconfigurations – Explorer**.

<Image align="center" caption="Clicking a Vulnerabilities data point opens the Infrastructural Vulnerabilities – Explorer on the right" src="https://files.readme.io/656bb7f49f2b59fdbf177ead80e5c7646a6bf2a8b4bb05c8abb46cb3532e73f1-image.png" />

For full guidance on navigating the explorers, reviewing finding details, and taking remediation actions, see the [Infrastructure Explorers user guide](https://docs.corestack.io/v6.0/docs/infrastructure-explorers)

## Widget Actions

### Expanding the Explorer View

Click the **expand** icon in the top-right corner of the explorer panel header to open the explorer in a larger, full-screen view. This is useful when reviewing a large number of issues or when you need to see all columns without scrolling. Click the icon again to return to the standard side-panel view.

### Using the Widget Options Menu

Click the **⋮** (options) icon in the top-right corner of the **Open Infrastructure Issues – Trend** widget header to access additional widget actions. The menu provides options such as downloading the chart, refreshing the widget data, and other widget-level controls. Available options may vary depending on your role and your organisation's configuration.

<Image align="center" caption="The ⋮ (options) icon in the Trend widget header provides download, refresh, and other widget-level actions" src="https://files.readme.io/2f14b357c4f7f0c7fc5a2492a16434d13377efc5798ee6f04a4a2a3b94a001be-image.png" />

### Adjusting Widget Filters

The trend chart supports both widget-level and dashboard-level filters that control which data is displayed.

**Widget-level filters** are accessed from the filter icon on the widget itself. You can filter by:

* Tenant
* Cloud Account(s)
* Cloud Provider(s)
* Issue Category (Vulnerabilities, Threats, Misconfigurations)
* Resource Category, Resource Type, Resource, and Resource ID
* Is KEV
* **Group Filters:** Vulnerability Severity, Misconfiguration Severity, Threat Severity
* Time range (15 presets, up to 365 days)
* Granularity (Days or Month)

**Dashboard-level filters** (Tenant, Cloud Provider(s), Cloud Account(s)) apply to all widgets on the Infrastructure Dashboard simultaneously.

To reset the widget to its default view, clear all applied filters.

## Frequently Asked Questions

### Q: Why does the chart show a sudden spike or drop at a specific date?

Spikes and drops typically reflect a bulk ingestion event — for example, a newly connected cloud account being scanned for the first time, a change in scan scope, or a remediation batch that closed many issues simultaneously. Check whether a new cloud account was connected or a scan policy was modified around that date. You can narrow the time range using the widget filter to isolate the change.

### Q: Can I see which specific issues drove a count on a particular date?

Yes. Click the data point for the date and issue type you want to investigate. The corresponding explorer opens pre-filtered to that snapshot, listing every issue that contributed to that count.

### Q: The chart shows data for a cloud provider I don't manage. How do I filter it out?

Use the dashboard-level **Cloud Provider** or **Cloud Account** filter at the top of the Infrastructure Dashboard to limit the view to the accounts you manage. You can also apply the same filters at the widget level using the widget filter panel.

### Q: How often is the trend data updated?

The trend chart reflects data from Test Customer 1's scheduled ingestion cycles. The data is not real time — counts reflect the state of your environment at the time of the last completed scan ingestion. Contact your Test Customer 1 administrator if you believe the data is stale.

## Troubleshooting

### The trend chart is blank or shows no data

**Cause:** No cloud accounts have been connected to AppSecOps, or the connected accounts have not yet completed a scan ingestion cycle.

**Solution:**

1. Navigate to `AppSecOps > Settings` and confirm that at least one cloud account is connected and shows a successful scan status.
2. If accounts are connected but no data appears, check whether the selected time range predates the first successful scan. Change the time range to a more recent period.
3. If the chart remains blank after confirming accounts and time range, contact Test Customer 1 support with your tenant ID, the cloud accounts connected, and the time range selected.

### Clicking a data point does not open an explorer panel

**Cause:** The data point may represent a zero count, or a browser session issue may be preventing the panel from loading.

**Solution:**

1. Confirm the data point you clicked has a non-zero count by hovering over it first — the tooltip should show a count greater than zero.
2. Refresh the page and attempt to click the data point again.
3. Clear your browser cache and reload the Infrastructure Dashboard.
4. If the panel still does not open, contact Test Customer 1 support with the issue type, the date of the data point, and your browser version.

### The explorer shows fewer issues than the count displayed on the chart tooltip

**Cause:** Dashboard-level or widget-level filters may be active that are reducing the explorer results, or the explorer may be applying default filters that differ from the chart's display filters.

**Solution:**

1. Check the widget filter panel and dashboard-level filters for any active selections that might exclude records.
2. Clear all filters on both the widget and the dashboard to see the full unfiltered explorer.
3. If the count still does not match after clearing all filters, contact Test Customer 1 support with the expected count from the tooltip, the actual count in the explorer, the issue type, and the date of the data point.
