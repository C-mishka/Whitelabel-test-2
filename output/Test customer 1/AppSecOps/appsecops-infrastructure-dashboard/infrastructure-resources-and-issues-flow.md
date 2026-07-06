---
title: Infrastructure Resources and Issues – Flow
excerpt: '  The user guide helps the users to visualize how security issues flow across cloud providers, resource categories, and issue types using the interactive Sankey chart on the AppSecOps Infrastructure Dashboard.'
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: AppSecOps
---
## Feature Overview

The **Infrastructure Resources and Issues – Flow** widget is part of the **AppSecOps** module's **Infrastructure Dashboard**. It renders an interactive Sankey chart that maps the flow of security issues from cloud providers through resource categories to issue types, giving teams a multi-dimensional view of their risk distribution across AWS, Azure, GCP, and OCI.

The chart is designed for Security Analysts, Cloud Engineers, Developers, SOC Personnel, and Operations and Compliance teams who need to understand where security risks originate, which resource categories carry the most issues, and which findings are actionable. It serves as a visual entry point for prioritizing remediation before drilling into specific findings in the Explorer.

The widget is available only within the Infrastructure Dashboard. It is not available from other AppSecOps dashboards.

<Callout icon="📘" theme="info">
  **Note:** The **Infrastructure Resources and Issues – Flow** widget is only visible if your organization has the appropriate product bundle and you have been assigned the appropriate roles and permissions. If the widget does not appear on the **Infrastructure Dashboard**, contact your Tenant Admin to confirm bundle activation and role assignment.
</Callout>

<br />

## How It Works

The Sankey chart visualizes issue flow across four sequential nodes:

* **Cloud Provider** (AWS, Azure, GCP, OCI)
* **Resource Category** (Compute, Identity, Security & Compliance, Databases, Containers)
* **Issue Type** (Vulnerabilities, Misconfigurations, Threats)

Each band connecting two nodes represents a flow path between that specific combination of cloud provider, resource category, and issue type. Bands are colour-coded to help identify issue types and provider origins at a glance.

Hovering over any band displays a tooltip identifying the **resource category** and the **issue type** (Vulnerability, Misconfiguration, or Threat) for that specific flow path.

Clicking a node on the right side (Vulnerabilities, Threats, or Misconfigurations) navigates directly to the **Infrastructure Issues Explorer**, pre-filtered by the selected issue type, where individual findings can be reviewed and remediated.

<br />

## Prerequisites

Before using this feature, confirm the following:

* **Roles and Permissions:** You have the necessary roles and permissions assigned in assigned in Test Customer 1 under the appropriate bundles.
* **Cloud Accounts:** At least one cloud account (AWS, Azure, GCP, or OCI) has been onboarded and scanned in Test Customer 1. Security issues appear only after at least one completed scan.
* **Access:** You can navigate to AppSecOps > Dashboard > Infrastructure Dashboard using the Test Customer 1 left navigation sidebar.

<br />

## Using Infrastructure Resources and Issues – Flow

#### Step 1: Open the Infrastructure Dashboard

In the left navigation pane, click **AppSecOps** to open the module. Click **Dashboard**, then use the dropdown at the top of the screen to select **Infrastructure Dashboard**.

<Image align="center" caption="Selecting Infrastructure Dashboard from the AppSecOps Dashboard dropdown" src="https://files.readme.io/ee8eab0d5129fd8bf90a16fe89283ca0d99a4191a8043a3278a5fb5fe146b73e-image.png" />

The Infrastructure Dashboard opens and displays all available widgets.

Scroll through the Infrastructure Dashboard to find the **Infrastructure Resources and Issues – Flow** widget. The widget displays a Sankey chart showing resource categories connected to issue types.

<Image align="center" caption="The Infrastructure Resources and Issues – Flow widget on the Infrastructure Dashboard" src="https://files.readme.io/26b9e77d710ef9e45c50c71a130d6606bf8c30b5f7cd597e904e4087e0336b08-image.png" />

#### Step 2: Read the Sankey Chart

The chart is organized across three nodes — Cloud Provider, Resource Category, and Issue Type — each representing a dimension of your security landscape. Each band represents a flow path connecting a specific combination of these dimensions. Band colour identifies the **issue type** to which it belongs.

<Image align="center" caption="Sankey chart — resource categories connected to issue types by color-coded bands" src="https://files.readme.io/54fc3d39d8100e49cfba718e4a842ca1e2c0ead6db88ba30977813a65c82cf1c-image.png" />

<br />

#### Step 3: Hover Over a Flow Band

To inspect a specific flow path, hover over any band or node. A tooltip appears identifying the **resource category** and the **issue type** (Vulnerability, Misconfiguration, or Threat) for that flow path.

<Image align="center" caption="Hovering over a band shows the resource category and issue type for that path" src="https://files.readme.io/52ce212119686e52a437a1491e0dd035ccc5ad6a15688992cc012bb63608b1a3-image.png" />

<br />

#### Step 4: Click a Band to Drill Down

Click any band or node to navigate directly to the **Infrastructure Issues Explorer**, pre-filtered by the dimensions of the selected path. For example, clicking the band between **Compute** and **Vulnerabilities** opens the Explorer showing only vulnerability findings in Compute resources.

<Image align="center" caption="Clicking a band opens the Infrastructure Issues Explorer pre-filtered by that path" src="https://files.readme.io/7b969c67ebe36859c86683072fa4ee42ae60d252525eef5a950bdd43cd31156b-image.png" />

<br />

<Callout icon="📘" theme="info">
  **Note:** The Explorer opens with filters automatically applied for the provider, resource category, and issue type of the path you clicked. You do not need to set filters manually.
</Callout>

#### Step 6: Review Findings in the Explorer

Use the Explorer table to review individual findings, assess severity, and plan remediation. The table includes the following columns: **Policy Name**, **Policy Description**, **Severity**, **Recommendation**, **Resource Category**, **Resource Type**, **Resource**, **Resource ID**, **Resource Name**, **Cloud Provider**, **Cloud Account**, **Region / Location**, **Resource Group**, **Source**, and **Actions**.

<Image align="center" caption="Explorer table showing all available columns for triage and remediation" src="https://files.readme.io/7a90e6c8b06b5fc74d7988463fb0b31360171264e1230083c9118dce8667217f-image.png" />

<Callout icon="👍" theme="okay">
  **Tip:** Use the breadcrumb at the top of the Explorer to navigate back to the Infrastructure Dashboard when you have finished reviewing a flow path's findings.
</Callout>

#### Step 7: View Issue Details

In the Explorer table, locate the **Actions** column. Click **View Details** next to any finding to open the full policy detail page for that specific rule violation, including the policy description, severity, and recommended remediation steps.

<Image align="center" caption="Clicking View Details opens the full policy and remediation detail_" src="https://files.readme.io/88ffda49274d37d2c934fcf320472894c8e6ea62441a1603d1e5b4aa5686a8cb-image.png" />

For full guidance on navigating the explorers, reviewing finding details, and taking remediation actions, see the [Infrastructure Explorers user guide](https://docs.corestack.io/v6.0/docs/infrastructure-explorers)

<br />

## Widget Actions

Each widget in the Infrastructure Dashboard has a set of options accessible from the widget toolbar at the top right. These options allow users to filter, expand, and take further actions on any chart.

**Filter**

Click the Filter icon in the widget toolbar to open or hide the filter panel. The filter panel shows any active filters and lets you add custom filters.

* **To add a filter:** Click **ADD+**, select the filter type from the dropdown, then select the values to filter by.
* **To remove a filter:** Click the filter chip to deselect it or clear it from the panel.
* **To hide the filter panel:** Click the Filter icon again.

**Expand View**

Click the Expand View icon in the widget toolbar to open the widget in full-screen mode. This is useful for reading dense charts with many data points. Click the icon again to return to the standard dashboard view.

**Actions**

Click the ellipsis icon in the widget toolbar to open the Actions menu. The following actions are available:

* **Export config:** Export the current widget configuration.
* **Subscribe:** Set up a subscription for automated delivery of this widget's data.
* **Download as CSV:** Download the chart data as a CSV file.
* **Download as PNG:** Save the current chart as a PNG image.

<br />

## Frequently Asked Questions

### What cloud providers are supported?

The widget supports **AWS**, **Azure**, **GCP**, and **OCI**.

### Can I filter the chart by a specific provider or issue type?

Yes. Click the **Filter** icon on the widget and use **ADD+** to add filters by Cloud Provider, Resource Category, Issue Type, or Fix Availability.

### Why does the chart show no data?

The chart requires at least one onboarded and active cloud account with completed security scan data. See the Troubleshooting section below if the widget appears empty.

<br />

## Troubleshooting

### The widget shows no data

**Cause:** No cloud accounts are onboarded, or a security scan has not yet completed for the active accounts.

**Solution:**

1. At least one cloud account (AWS, Azure, or OCI) must be onboarded and active on the platform.
2. Confirm that a security scan has been run for the account. Scans may take several minutes to complete after onboarding.
3. If accounts are active and scans have completed but no data appears, contact your Test Customer 1 administrator.

### Clicking a band does not open the Explorer

**Cause:** The widget may not have fully loaded, or a browser extension is interfering with click events on the chart.

**Solution:**

1. Wait for the widget to fully load — a loading indicator may appear briefly.
2. Refresh the browser page and navigate back to the Infrastructure Dashboard.
3. If the issue continues, try disabling browser extensions and reloading the page.

### The Explorer does not reflect the expected filters after clicking a band

**Cause:** The wrong band may have been clicked, or the click was not registered cleanly.

**Solution:**

1. Return to the Infrastructure Dashboard and click the intended band again.
2. Confirm the Explorer URL contains the expected filter parameters for provider, category, and issue type.
3. If filters are still missing, clear existing Explorer filters and retry the drill-down from the Sankey chart.

### The Infrastructure Dashboard is not visible under AppSecOps > Dashboard

**Cause:** The Infrastructure Dashboard may not be configured for your tenant, or your role does not include access to it.

**Solution:**

1. Confirm your role includes the necessary permissions in assigned in Test Customer 1 under the appropriate bundles.
2. Check with your Test Customer 1 administrator that the Infrastructure Dashboard has been enabled for your tenant.
3. If your role was recently updated, log out and log back in to refresh your permissions.
