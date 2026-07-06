---
title: Optimization Dashboard - Custom
deprecated: false
hidden: true
metadata:
  robots: index
category:
  uri: FinOps
---
## Feature Overview

The Custom Optimization Dashboard is a centralized view within Test Customer 1's **FinOps** module that surfaces cost optimization recommendations triggered by your auto-remediation workflows. It is relevant when your organization has Automation Workflows configured and wants a single place to track, approve, and measure the impact of those recommendations — rather than managing them across individual workflow views.

This dashboard is most valuable to **FinOps Admins** and **FinOps Practitioners** who are accountable for cloud cost reduction targets and need visibility into both what savings are possible and what has already been realized. It is not a general-purpose cost explorer; it is specifically scoped to recommendations that flow through your workflow automation layer.

> **Note:** This dashboard is only visible when the **Automation Workflows** option is enabled in your account's Advanced Settings. If you have not enabled this yet, start with the [Enabling the Dashboard](#enabling-the-dashboard) section.

## How It Works

When an Automation Workflow detects a cloud resource matching an optimization rule — such as an undersized or idle VM — it generates a recommendation and surfaces it in this dashboard. From there, users can evaluate the current SKU against the recommended SKU, review the potential savings, and approve or reject the remediation. Once a remediation is executed, the savings shift from _Potential_ to _Realized_ and accumulate over time.

The dashboard is a lagging indicator of your workflow activity — it reflects what your automation has found and what action has been taken, not a live scan of your entire cloud estate.

## Prerequisites

Before you begin, ensure the following:

* **Role (Dashboard access)**: You have the **FinOps Admin** or **FinOps Practitioner** role assigned in Test Customer 1. [VERIFY: Confirm exact role(s) required to access this dashboard]
* **Role (Enable Automation Workflows)**: You have the **Account Admin** role or above to access Advanced Settings. [VERIFY: Confirm which admin level can toggle the Automation Workflows setting]
* **Remediate ACL**: If you intend to approve or act on remediation recommendations, your role must have the **Remediate** access right enabled — contact your Account Admin if you are unsure.
* **Module access**: You can navigate to `FinOps > Cost Optimizer` in the Test Customer 1 left navigation.
* **Settings access**: You can navigate to `Settings > Account Management > Account Info > Advanced Settings`.
* **Automation Workflows configured**: At least one Automation Workflow must be active in your account for recommendations to appear in the dashboard.

## Enabling the Dashboard

The Custom Optimization Dashboard must be turned on before it appears in the FinOps menu. This is a one-time configuration per account.

Navigate to `Settings > Account Management > Account Info > Advanced Settings`. Move the **Automation Workflows** slider to the right to enable it, then click **Save Configuration**.

<Image align="center" border={true} src="https://files.readme.io/2432e3a275ca3a38b72244e542a57fa3aeb914dc8fc0c465450b4e089f9f5f9f-e35.png" className="border" />

## Using the Custom Optimization Dashboard

Navigate to `FinOps > Cost Optimizer > Optimization - Custom`. The Custom Optimization Dashboard loads.

<Image align="center" border={true} src="https://files.readme.io/6628ee62b4148b3883180c56bf236532ff60c4a9562beb9c115acc8cda7004fc-e36.png" className="border" />

### Review the Summary Cards

At the top of the dashboard, review the five summary cards:

**Potential Savings** — Total savings available from pending recommendations.

**Realized Savings** — Savings achieved from completed remediations.

**Total Recommendations** — All recommendations triggered by workflows.

**Rejected Recommendations** — Recommendations dismissed from workflows.

**Pending for Approval** — Recommendations awaiting a decision.

<Image align="center" border={true} src="https://files.readme.io/2d0296cac14dd8b7af258bcfcc56d5074b50257d9366d477ab20b6133ae7bc88-e37.png" className="border" />

### Adjust the Time Range Filter

Click the **Time Range** drop-down at the top of the dashboard, select the time period you want to analyze, and click **Ok**.

<Image align="center" border={true} src="https://files.readme.io/f1095affc4e822e92538a069bf2eb659d96da5d3ac89d402facdbddfb7d51ea8-e38.png" className="border" />

> **Note:** The **Time Range** and **Currency** filters are always visible and cannot be removed. You can change their values at any time.

### Add a Custom Filter

Click **ADD+** in the filter bar to refine the data further.

<Image align="center" border={true} src="https://files.readme.io/f5ae0664cd2951ccd38706dc0c890dbcaa9cd5cbd23224289214849a51662160-e39.png" className="border" />

Select a filter type — for example, **Account** — then choose the required values from the drop-down and click **Ok**.

### Explore the Three Dashboard Tabs

The dashboard contains three tabs. Click each tab to view the relevant data:

**Realized Savings** — Resources where remediations have been completed. Columns: Cloud Account Name, Resource Name, Region/Location, Optimization Type, Realized Savings.

**Potential Savings** — Resources with pending optimization opportunities. Columns: Cloud Account Name, Resource Name, Region/Location, Optimization Type, Current SKU, Recommended SKU, Potential Savings.

**Manage Workflow Recommendations** — All workflow-triggered recommendations and their current status. Columns: Cloud Account Name, Resource Name, Region/Location, Optimization Type, Current SKU, Recommended SKU, Potential Savings, Remediation Status.

<Image align="center" border={true} src="https://files.readme.io/2bb2b533a04ad0bff2260b7857963603b723f05a33a9adca0ff88a7e7b347550-e40.png" className="border" />

### Review Remediation Status

In the **Manage Workflow Recommendations** tab, check the **Remediation Status** column to see the current state of each recommendation.

### Search and Navigate Results

Use the **Search** box to find a specific resource, account, or recommendation by name.

Use the **forward** and **backward** arrows at the bottom of the table to page through results.

## Frequently Asked Questions

### Q: I enabled Automation Workflows and saved the configuration, but the dashboard still doesn't appear. What should I do?

Refresh the page after saving — the left navigation menu sometimes requires a reload to update. If the dashboard still doesn't appear, confirm that you clicked **Save Configuration** after toggling the slider. If the issue persists, verify that your role includes access to the **FinOps** module and contact your **Account Admin** to confirm the setting was saved successfully.

### Q: The dashboard is showing no recommendations. Why?

The dashboard only shows recommendations triggered by Automation Workflows. If no workflows have run, or if no resources triggered a recommendation during the selected time range, the dashboard will be empty. Navigate to `Settings > Automation Workflows` to confirm that workflows are configured and have been active during your selected time period.

### Q: Can I remove the Time Range and Currency filters?

No. These two filters are permanently displayed and cannot be removed from the dashboard. You can change their values at any time by clicking the drop-down and selecting a new option.

### Q: Do I need a special permission to act on recommendations in the Manage Workflow Recommendations tab?

Yes. Approving or rejecting remediation recommendations requires the **Remediate** access right to be enabled on your role. If you can see the dashboard but cannot act on recommendations, contact your **Account Admin** to enable the Remediate ACL on your role.

### Q: Can I export data from the Custom Optimization Dashboard?

[VERIFY: Confirm whether export functionality such as CSV download is available on this dashboard and update this answer with the steps if confirmed.]

## Troubleshooting

### "Optimization - Custom" is not visible in the Cost Optimizer menu

**Cause:** The Automation Workflows setting has not been enabled in Advanced Settings, or the configuration change was not saved.

**Solution:**

Navigate to `Settings > Account Management > Account Info > Advanced Settings`.

Confirm the **Automation Workflows** slider is in the enabled (right) position.

Click **Save Configuration**.

Return to `FinOps > Cost Optimizer` and check whether **Optimization - Custom** now appears.

If the option is still missing after saving, contact Test Customer 1 support with your account name and a screenshot of the Advanced Settings page showing the current slider state.

### The dashboard shows no data after applying filters

**Cause:** The selected combination of filters (time range, tenant, account, or provider) returns no matching recommendations for that period.

**Solution:**

Remove one or more custom filters using the filter bar.

Change the **Time Range** to a broader period.

Navigate to `Settings > Automation Workflows` and confirm that at least one workflow was active and triggered recommendations during the selected period.

If you expect data to be present but the dashboard remains empty, contact Test Customer 1 support with your account name, the exact filters applied, and the selected time range.

### Remediation Status is not updating after taking action on a recommendation

**Cause:** Status propagation after a remediation action can take several minutes.

**Solution:**

Wait 5–10 minutes and refresh the page.

If the status has not updated, navigate to `Settings > Automation Workflows` and check whether the relevant workflow shows an error.

Note the workflow name, resource name, and any error message displayed.

If the status remains stuck or the workflow shows a persistent error, contact Test Customer 1 support with the workflow name, resource name, error message, and the time the action was taken.

## Related Resources

[Cost Optimizer Overview](https://docs.corestack.io/docs/cost-optimizer)

[FinOps Module Overview](https://docs.corestack.io/docs/finops-overview)

[Test Customer 1 Role-Based Access Control](https://docs.corestack.io/docs/role-based-access-control-rbac)

<br />

<br />

## Revision History

| Date       | Version | Author | Changes             |
| ---------- | ------- | ------ | ------------------- |
| 2026-03-04 | 1.0     | —      | Initial publication |
