---
title: ' Infrastructure Issues - by Severity and Account'
excerpt: >-
  This user guide provides step-by-step instructions to investigate cloud
  security issues by account using Test Customer 1 AppSecOps Infrastructure Dashboard.
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: AppSecOps
---
## Feature Overview

The **Infrastructure Issues – by Severity and Account** widget is an interactive heatmap within Test Customer 1's **AppSecOps** module that displays security issue counts across cloud accounts, segmented by issue type — **Vulnerabilities**, **Misconfigurations**, and **Threats**. It is most relevant when security and operations teams need a consolidated, at-a-glance view of risk concentration across multiple cloud accounts without switching between individual account views.

This feature is most valuable to **Security Analysts and SOC Engineers** identifying high-risk accounts for immediate review, **Cloud Account Owners and DevOps Leads** monitoring their account's security posture, and **CISOs and Security Managers** requiring executive-level visibility into account-level risk distribution. The widget is a visualization and navigation tool — it does not perform remediation or automated response.

<Callout icon="📘" theme="info">
  **Note:** The steps in this guide use **Vulnerabilities** as an example. The same workflow applies when navigating from Misconfigurations or Threats cells.
</Callout>

<Callout icon="📘" theme="info">
  **Note:** **Infrastructure Issues - by Severity and Account** widget your organization has the appropriate product bundle and you have been assigned the appropriate roles and permissions. If the widget does not appear on the **Infrastructure Dashboard**, contact your Tenant Admin to confirm bundle activation and role assignment.
</Callout>

## How It Works

Test Customer 1 aggregates security issue counts from connected cloud accounts on a scheduled basis and surfaces them in the **Infrastructure Issues – by Severity and Account** widget as a colour-coded heatmap. Each row represents a cloud account, and each column represents an issue type — Vulnerabilities, Misconfigurations, or Threats. Colour intensity indicates count density, with darker cells reflecting higher issue concentrations. Hovering over a cell reveals a tooltip showing the account name, total count, and a severity breakdown. Selecting a cell navigates to the respective explorer for that issue type, pre-filtered for the selected account, where individual security issues can be reviewed, scored, and investigated for prevalence across the cloud estate.

<br />

## Prerequisites

Before you begin, ensure the following:

* **Roles and Permissions:** You have the necessary roles and permissions assigned in Test Customer 1 under the appropriate bundles.
* **Cloud Accounts:** At least one cloud account (AWS, Azure, or OCI) has been onboarded and scanned in Test Customer 1.
* **Access:** You can navigate to **AppSecOps > Dashboard > Infrastructure Dashboard** using the Test Customer 1 left navigation sidebar.

<br />

## Using the Infrastructure Issues – by Severity and Account Widget

Navigate to **AppSecOps > Dashboard > Infrastructure Dashboard** using the left navigation sidebar, then select **Infrastructure Dashboard** from the dashboard dropdown at the top of the page.

<Image align="center" caption="Selecting Infrastructure Dashboard from the AppSecOps dashboard dropdown" src="https://files.readme.io/97596580ee487e8de72669e012b055bef9dd49df51e1a9a87878375a9c5d9c42-image.png" />

Scroll down to the **Infrastructure Issues – by Severity and Account** widget. The heatmap displays all active cloud accounts with non-zero issue counts, with columns for Vulnerabilities, Misconfigurations, and Threats.

<Image align="center" caption="Infrastructure Issues – by Severity and Account widget displaying accounts with colour-coded issue counts" src="https://files.readme.io/baddcae2e5cc16ee19e43a6043c14a5fc577b23ebff8fc5c8e61d87dffbb0560-image.png" />

### Step 1: View an Account's Security Issue Summary

Hover over any cell in the heatmap to see a tooltip showing the account name, total issue count for that cell, and a severity breakdown — Critical, High, Medium, and Low — along with a count of resources with no issues.

<Image align="center" caption="Tooltip showing account name, total count, and severity breakdown for a hovered cell" src="https://files.readme.io/bc1a25835cb81372703619c33eea0680b931853ba8ddeb6d8f1fa4899b70bb78-image.png" />

### Step 2: Open the Security Issues Explorer for an Account

Select a cell under any issue type column for the account to investigate. The respective explorer opens, pre-filtered for the selected account. In this example, selecting a cell under **Vulnerabilities** opens the **Infrastructural Vulnerabilities – Explorer**.

The Explorer displays a full table of individual security issues. For Vulnerabilities, the columns include: **Issue ID**, **Title**, **Finding ID**, **Issue Type**, **CVSS**, **Severity**, **EPSS**, **Is KEV**, **Description**, **Resource Category**, **Resource Type**, **Resource ID**, **Resource Name**, **Resource Group**, **Cloud Account**, **Region**, **Fix Availability**, **Prevalence**, **Recommendation**, **Detected At**, **Created Date**, **Modified Date**, and **Ingested Date**.

In the Explorer table, locate the issue to investigate. Under the Actions column on the right side of the page, select View Details. The issue detail page opens.

<Image align="center" caption="Infrastructural Vulnerabilities – Explorer displaying security issues for the selected account" src="https://files.readme.io/c36b5210da4a89d5285d5308dd05f668683a3bdae6c993e5d2da5751ba667777-image.png" />

For full guidance on navigating the explorers, reviewing finding details, and taking remediation actions, see the [Infrastructure Explorers user guide](https://docs.corestack.io/v6.0/docs/infrastructure-explorers)

## Widget Actions

### Apply Filters

Select the **Filter** icon at the top of the widget to open the filter panel. The available filters are:

* **Tenant:** Filter by tenant (for multi-tenant environments)
* **Cloud Account:** Filter by one or more onboarded cloud accounts
* **Issue Type:** Filter by issue type (Vulnerabilities, Misconfigurations, Threats)
* **Severity:** Filter by severity level (Critical, High, Medium, Low)

Select **ADD+** to add a custom filter condition, then select the filter type and values from the dropdown that appears. Select the Filter icon again to hide the panel.

<Image align="center" caption="Filter icon on the Infrastructure Issues – by Severity and Account widget" src="https://files.readme.io/f692af377a26bac049e7e7f7be06622d764c8b3998813a4c4767e0a4c55e095d-image.png" />

### Expand the Widget View

Select the **Expand View** icon at the top of the widget to open the heatmap in a full-screen view. Select the icon again to return to the standard dashboard view.

### Use the Actions Menu

Select the **ellipsis icon (⋮)** at the top of the widget to open the actions menu and take the relevant action on the widget.

<Image align="center" caption="Actions menu options: Export config, Download as CSV, and Subscribe" src="https://files.readme.io/cf1c3c79cbcd8e9a263ba93724b7cba23f4cb73b1df907dede6bb2ab807826ac-image.png" />

<br />

## Frequently Asked Questions

### Q: Can users select cells for all three issue types — Vulnerabilities, Misconfigurations, and Threats?

Yes. Selecting a cell under any of the three issue type columns navigates to the respective explorer for that issue type, pre-filtered for the selected account. The steps in this guide use Vulnerabilities as an example, but the same workflow applies for Misconfigurations and Threats.

### Q: Why does the widget show no data for some accounts?

An account with no visible cells either has no connected cloud account data, has not completed a security scan, or has zero issues recorded in the current scan cycle. Verify that the account is onboarded and that at least one scan has completed. If the account appears elsewhere in the dashboard but not in this widget, check whether active filters are excluding it — clear all filters and reload.

### Q: Do the filters applied in the widget carry over when an explorer opens?

Yes. When users select an issue type cell, the selected cloud account is applied as a filter in the respective explorer automatically. Additional filters can be added or modified within the explorer using its own filter panel.

### Q: How current is the data shown in the heatmap?

The heatmap reflects results from the most recent completed security scan for each connected account. It is not a real-time view — data updates after each scheduled scan cycle completes. If data appears outdated, confirm that recent scans have completed successfully.

<br />

## Troubleshooting

### The Infrastructure Dashboard or widget is not visible

**Cause:** The user role may not include AppSecOps permissions, or the AppSecOps module may not be enabled for the organization.

**Solution:**

1. Confirm with a Test Customer 1 administrator if you have the necessary roles and permissions assigned under the appropriate bundles.
2. Ask the administrator to verify that the AppSecOps module is enabled for the organization.
3. Log out and back in to refresh the session after any role changes.
4. If the module is enabled and the role is correct but the widget remains invisible, contact Test Customer 1 support with the account ID and the role currently assigned to the user.

### Selecting a cell does not open the explorer

**Cause:** The cell may have a zero count, or there may be a session or loading issue preventing navigation.

**Solution:**

1. Confirm that the selected cell has a non-zero issue count — cells with zero counts are not navigable.
2. Refresh the page, navigate back to the Infrastructure Dashboard, and try selecting the cell again.
3. If the issue persists on cells with non-zero counts, contact Test Customer 1 support with the account name, the issue type column selected, and the approximate timestamp of the attempt.

### The explorer opens but shows no results

**Cause:** The account filter carried from the widget may not match any records in the current scan data, or the most recent scan may not have completed for that account.

**Solution:**

1. In the explorer, open the filter panel and review the active filter conditions. Remove or broaden any filters that may be excluding results.
2. Confirm that a scan has completed recently for the selected cloud account.
3. If issues are expected but remain absent after clearing all filters, contact Test Customer 1 support with the account ID, the issue type selected, and the approximate timestamp of the most recent scan.
