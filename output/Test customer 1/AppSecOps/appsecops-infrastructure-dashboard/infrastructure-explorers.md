---
title: '  Infrastructure Explorers'
excerpt: >-
  This user guide will help the users to learn how to view, search, filter, and
  investigate vulnerabilities, threats, and misconfigurations across your cloud
  infrastructure using the Test Customer 1 AppSecOps Infrastructure Explorers.
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: AppSecOps
---
## Feature Overview

The **Infrastructure Explorers** widget is a security investigation tool within Test Customer 1's **AppSecOps** module, available on the **Infrastructure Dashboard**. It surfaces three categories of cloud security findings in a single widget — vulnerabilities, threats, and misconfigurations — each accessible as a dedicated tab backed by a sortable, filterable, and searchable table.

The widget is most relevant when the development, security or Ops teams need to triage active findings, investigate a specific CVE or policy violation, or take remediation actions directly without leaving the dashboard.

<Callout icon="📘" theme="info">
  **Note:** **The Infrastructure Explorers** widget is visible only if your organization has the appropriate product bundle and you have been assigned the appropriate roles and permissions.  If the widget does not appear on the **Infrastructure Dashboard**, contact your Tenant Admin to confirm bundle activation and role assignment.
</Callout>

## How It Works

Test Customer 1 regularly collects security findings from connected cloud accounts, links each finding to the affected resource, and adds extra metadata — CVSS and EPSS scores for vulnerabilities, intent labels from cloud detection for threats, and policy severity for misconfigurations. These enriched findings appear in the **Infrastructure Explorers** widget as paged tables. Users can filter results, open detail views for investigation, remediate findings (suppress or auto-fix) from the table. All three tabs use the same filter bar, search box, and options menu; each tab has its own columns, default sort, and detail view.

## Prerequisites

Before you begin, ensure the following:

* **Roles and Permissions:** You have the necessary roles and permissions assigned in assigned in Test Customer 1 under the appropriate bundles.
* **Cloud accounts:** At least one cloud account (AWS, Azure, GCP, or OCI) has been onboarded and scanned in Test Customer 1. Security issues appear only after at least one completed scan.
* **Access:** You can navigate to **AppSecOps > Dashboard > Infrastructure Dashboard** using the Test Customer 1 left navigation sidebar.

## Vulnerability Explorer

The **Vulnerability Explorer** tab surfaces known CVEs and vulnerability findings detected across your cloud resources, correlated with CVSS, EPSS, and CISA KEV data. Use it to assess exposure breadth, priorities remediation by exploitability, or investigate a specific CVE across multiple accounts and regions.

### Viewing the Vulnerability Explorer

Navigate to **AppSecOps > Dashboard > Infrastructure Dashboard** and scroll to the **Infrastructure Explorers** widget. Click the **Vulnerabilities** tab.

<Image align="center" caption="Infrastructure Explorers widget showing the three tabs: Vulnerabilities, Threats and Misconfigurations" src="https://files.readme.io/b56485d9742283228a36b459f992ed162d37e18e3088ff6e3f2a342e2a79e2fe-image.png" />

The table loads and displays up to 100 records per page, sorted by severity descending by default. Each row represents a unique finding. The table includes the following columns:

<Callout icon="📘" theme="info">
  **Note:** The columns displayed in the table may vary based on the user's selection.
</Callout>

| Column                | Description                                                                                                       |
| --------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Issue ID**          | Unique identifier of vulnerabilty, (typically a CVE) used to track issue across security databases.               |
| **Title**             | Short title describing the vulnerability.                                                                         |
| **Finding ID**        | Unique identifier for this specific vulnerability instance detected on a resource.                                |
| **Issue Type**        | Category of the security issue (e.g. Vulnerability).                                                              |
| **CVSS**              | Common Vulnerability Scoring System indicating the technical severity of the vulnerability (0-10)                 |
| **Severity**          | Normalized severity level assigned to the vulnerability (Critical, High, Medium, or Low)                          |
| **EPSS**              | Exploit Prediction Scoring System value estimating likelihood that the vulnerability is exploited in the wild.    |
| **Is KEV**            | Indicates whether the vulnerability is listed in CISA’s Known Exploited Vulnerabilities (KEV) catalog.            |
| **Description**       | Detailed explanation of the vulnerability and its potential security impact.                                      |
| **Resource Category** | High-level category of the affected resource (e.g. Compute, Storage, Network).                                    |
| **Resource Type**     | Specific cloud service or resource type where the vulnerabilty was detected (e.g. EC2 Instance, Container Image). |
| **Resource ID**       | Unique identifier of the cloud resource associated with the finding                                               |
| **Resource Name**     | Name assigned to the affected resource in the cloud environment.                                                  |
| **Resource Group**    | Logical grouping of related resources used for management and organization.                                       |
| **Cloud Account**     | Cloud account where the affected resource resides.                                                                |
| **Region**            | Cloud region where the resource is deployed.                                                                      |
| **Fix Availability**  | Indicates whether a vendor patch or remediation is available for the vulnerability.                               |
| **Prevalence**        | Number of resources affected by this vulnerability. Click the icon to open the **Prevalence** view.               |
| **Recommendation**    | Suggested remediation steps to resolve or mitigate the vulnerability.                                             |
| **Detected At**       | Timestamp when the vulnerability was first detected on this resource.                                             |
| **Created Date**      | Date when the vulnerability entry was originally pushed in the vulnerability databases.                           |
| **Modified Date**     | Last updated date for the vulnerability record in the National Vulnerabilty Database.                             |
| **Ingested Date**     | Date when this vulnerability data was ingested into the platform.                                                 |
| **Actions**           | Per-row actions, including **View Details**.                                                                      |

<Image align="center" caption="Vulnerabilities tab showing the full column set including Issue ID, CVSS, EPSS, Is KEV, and Actions" src="https://files.readme.io/bcd03e7895bd71ee9391e351b63efe54ff3319040e57f89f3090e387ef42750b-image.png" />

### Searching for Vulnerabilities

1. Type your search term in the **Search** box at the top of the **Infrastructure Explorers** widget. The table filters in real time as you type.

<Image align="center" caption="Search box in the Infrastructure Explorers widget with a search term entered" src="https://files.readme.io/0b196e06281567ea5afac5dd3205ac94b343c449fc00520e1d98a4724df6ace6-image.png" />

2. To clear the search, delete the text from the Search box. The table reloads all records.

### Filtering Vulnerability Data

1. Click the **Filter** icon in the **Infrastructure Explorers** widget header. The filter panel expands.

<Image align="center" caption="Infrastructure Explorers filter panel showing the Tenant global filter and the ADD+ button for custom filters" src="https://files.readme.io/91faabb79a2de4b504d02c3b2985696a048a2364b76826fcb59fdc44b4bbe179-image.png" />

2. Click **ADD+** to add a filter condition. Select a filter attribute from the drop-down.

<Image align="center" caption="Filter panel with ADD+ selected and filter attribute drop-down visible" src="https://files.readme.io/0aad2a368c5063a1c976e86e5614ffbffeb883c47309f5ecce86a559810a7989-image.png" />

3. Select a filter attribute. For example, select **Severity** to filter by severity level. Supported attributes include **Severity, Cloud Provider, Cloud Account, Region, Resource Category, Resource Type,** and **Resource**.
4. Click the value drop-down for the selected attribute and choose one or more values.
5. Click **Ok** to apply the filter. The table updates immediately.

To remove a filter, click the **×** next to it in the filter panel. To hide the panel without clearing filters, click the **Filter** icon again.

### Viewing CVE Details

1. Locate the vulnerability you want to investigate in the table.

2. Click **View Details** in the **Actions** column, or click the **Issue ID** link directly. The CVE detail page opens.

<Image align="center" caption="Vulnerabilities table row with the View Details link highlighted in the Actions column" src="https://files.readme.io/0b5ea465c668f2bad12535baed3efb7e6396f66ab6d9fb593e4d29bfcee01c2f-image.png" />

3. Review the summary banner at the top of the page. It shows four key metrics:

* **Severity:** The severity rating. For CVE-based vulnerabilities, the rating is sourced from NVD. For GHSA-based vulnerabilities, it is sourced from GitHub Security Advisories.
* **CVSS:** The CVSS base score using v3.1 when available. If v3.1 is unavailable, the system falls back to v4.0 or v2.0.
* **Vulnerability Age:** The number of days since the CVE was published in NVD.
* **Prevalence:** Click this icon to view the prevalence vulnerabilities breakdown across all supply chain components, organizational entities, and infrastructure comp.

<Image align="center" caption="CVE detail page showing the Severity, CVSS, Vulnerability Age, and Prevalence icons at the top" src="https://files.readme.io/ee58eff0455ac97ae57f3b25e6f83f21de5d2b204a1195798417c54f6aa25de9-image.png" />

4. The **Basics** tab is selected by default. It contains three sections: Basic Details (description, issue type, affected component), Key Dates (detected, created, and modified dates), and Identifiers (CVE ID, Finding ID, resource hierarchy).

<Image align="center" caption="CVE detail page showing the Basics tab with Basic Details, Key Dates, and Identifiers sections" src="https://files.readme.io/b82c4cbf3b1274d8b75193f8fafa4c25db92fc06a7a47cf1c84456a2d9c1b0bc-image.png" />

5. Click the **Scores & Vectors** tab to view the full CVSS breakdown and EPSS percentage.

<Image align="center" caption="Scores & Vectors tab showing the CVSS score breakdown and EPSS percentage" src="https://files.readme.io/e6593c507bfe4e09cf7f582b7102c5b09b39bfa6f55d96ec642e8696b1b2f783-image.png" />

6. Click the **Reference Links** tab to view external references: advisories, solutions, tools, and available fixes.

<Image align="center" caption="Reference Links tab showing advisory and fix reference links from NVD" src="https://files.readme.io/ac3a97a610938622a113d9b222a7fe7d8ef096b4318f6f4f18b4fd8d878fd56d-image.png" />

7. Click the back arrow at the top of the page to return to the **Vulnerabilities** tab.

### Viewing Vulnerability Prevalence

1. Locate the vulnerability you want to investigate.

2. Click the **Prevalence** icon in the **Prevalence** column for that row.

<Image align="center" caption="Vulnerabilities table showing the Prevalence column with the icon highlighted for a specific row" src="https://files.readme.io/6006ede435801201f36044d20c26927444fb150b86b3a78226dc3473dab0f2ed-image.png" />

Alternatively, open the CVE detail page and click the **Prevalence** icon in the summary banner.

3. Review the three summary counters: **Affected Supply Chain**, **Affected Organizational Entities**, and **Affected Infra Resources**.

<Image align="center" caption="Prevalence view showing three summary counters at the top for Supply Chain, Organizational Entities, and Infrastructure" src="https://files.readme.io/f0ea2c05dc39dce205218958a4c8ed558247d4239270ac2a335281f684fbd419-image.png" />

4. Click the **+** icon to expand each section:

* **Supply Chain Prevalence:** Shows software components that contain this vulnerability and the infrastructure they run on. Users can view the related details in these columns: Component Type, Component Name (Version), Project Name, Resource Category, Resource Type, Resource, Resource ID, Resource Name, Cloud Account.
* **Prevalence across Organizational Entities:** Shows which Projects, Applications, and Portfolios own affected resources.
* **Infrastructure Prevalence:** Shows which cloud resources are directly affected. Users can view the related details in these columns: Category, Resource Type, Resource ID, Resource Name, Cloud Account.

5. Click the back arrow to return to the **Vulnerabilities** tab.

<br />

## Threat Explorer

The **Threats** tab surfaces active threat alerts and suspicious activity findings from cloud-native detection services (such as AWS GuardDuty and Microsoft Defender). Use it to triage unresolved alerts, investigate the intent behind suspicious activity, or update alert status as part of your incident response workflow.

### Viewing the Threat Explorer

Navigate to **AppSecOps > Dashboard > Infrastructure Dashboard**, scroll to the **Infrastructure Explorers** widget, and click the **Threats** tab.

<Image align="center" caption="Infrastructure Explorers widget with the Threats tab selected showing the full column set" src="https://files.readme.io/444002115a28bd91ab8fb1ed1b10d8cc3aa98f51215dbde6224c8ce6f97cd439-image.png" />

The table loads sorted by severity descending (critical first) by default. Each row represents a unique threat alert. The table includes the following columns:

<Callout icon="📘" theme="info">
  **Note:** The columns displayed in the table may vary based on the user's selection.
</Callout>

| Column                | Description                                                                                           |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| **Alert ID**          | Unique identifier for the threat alert generated by the detection system.                             |
| **Title**             | Short title describing the detected threat activity.                                                  |
| **Findings Type**     | Category of the finding (e.g., Threat detection alert).                                               |
| **Intent**            | Indicates the suspected attacker intent (e.g., reconnaissance, credential access, data exfiltration). |
| **Severity**          | Risk level assigned to the threat based on potential impact and confidence.                           |
| **Status**            | Current status of the alert (e.g., Open, Acknowledged, Resolved)                                      |
| **Activity Time**     | Timestamp when the suspicious activity occurred or was observed.                                      |
| **Description**       | Details about the detected activity and why it was flagged as a potential threat                      |
| **Recommendation**    | Recommended response actions to investigate or mitigate the threat.                                   |
| **Resource Category** | High-level category of the affected resource (e.g. Compute, Identity).                                |
| **Resource Type**     | Specific type of cloud resource associated with the threat activity.                                  |
| **Resource ID**       | Unique identifier of the affected cloud resource.                                                     |
| **Resource Name**     | Name of the resource involved in the detected activity                                                |
| **Resource**          | Combined resource identifier or display name used for quick reference.                                |
| **Resource Group**    | Logical grouping of related resources within the cloud environment.                                   |
| **Cloud Account**     | Cloud account where the threat activity occurred.                                                     |
| **Region / Location** | Cloud region where the affected resource is located.                                                  |
| **Actions**           | Per-row actions, including **View Details**.                                                          |

### Viewing Threat Details

1. Locate the threat alert you want to investigate in the table.

2. Click **View Details** in the **Actions** column for that row. The threat detail view opens with two tabs: **Threat Details** and **Threat Details – JSON**.

<Image align="center" caption="Threats tab with the View Details link highlighted in the Actions column for a specific alert" src="https://files.readme.io/10f72fceec1ec8d08ff1d18368654999089101cb5390477f7e8bd3f64d10c046-image.png" />

3. The **Threat Details** tab is selected by default. Review the alert details displayed in the various fields, including title, severity, status, intent, activity time, source, and affected resource information.

<Image align="center" caption="Threat Details tab showing alert fields including severity, status, intent, and resource information" src="https://files.readme.io/76698ba60b6096086c8f3993ac865ea852e7be331e1ec1d0006a668615f62756-image.png" />

4. Click the **Threat Details – JSON** tab to view the raw JSON payload from the detection source. You can download the JSON file from this tab.

<Image align="center" caption="Threat Details - JSON tab showing the raw alert JSON with a download option" src="https://files.readme.io/ebdac914f11aa06b9a0528a2b0e81c08470e7c4a1ac1e1d235e3cfaa4f5a8642-image.png" />

5. Click the back arrow to return to the **Threats** tab.

### Searching and Filtering Threats

Use the **Search** box to search by Alert ID, Finding ID, Resource ID, or Resource Name. To filter by status, severity, or other attributes:

1. Click the **Filter** icon in the widget header. The filter panel expands.

2. Click **ADD+** and select a filter attribute. Supported attributes include **Severity, Status, Cloud Provider, Cloud Account, Region, Resource Category, Resource Type**, and **Resource**.

3. Select one or more values from the value drop-down and click **Ok**. The table updates immediately.

### Exporting Threat Data

1. Click the **ellipses** **⋮** icon in the top-right corner of the **Infrastructure Explorers** widget header to open the widget options menu.

<Image align="center" caption="Infrastructure Explorers widget header with the ⋮ options icon and open action menu" src="https://files.readme.io/71ffb8dbf7523bde6945097d72d7fb4a5b192f701911b582c1f16588ade2b7cd-image.png" />

2. Select **Download** from the menu.
3. Choose **CSV** or **XLSX** as the export format. The file downloads to your local machine. Export supports up to 50,000 rows.

<br />

## Misconfiguration Explorer

The **Misconfiguration Explorer** tab surfaces policy violations and configuration drift identified across your connected cloud accounts. Each row represents a specific policy breached on a specific resource. Use it to identify non-compliant resources, prioritise fixes by severity, or take remediation actions such as suppressing or auto-fixing findings.

### Viewing the Misconfiguration Explorer

Navigate to **AppSecOps > Dashboard > Infrastructure Dashboard**, scroll to the **Infrastructure Explorers** widget, and click the **Misconfigurations** tab.

<Image align="center" caption="Infrastructure Explorers widget with the Misconfigurations tab selected showing policy name, severity, and resource columns" src="https://files.readme.io/b98335868fb29b9e9cb0ae0fa8aefb0557887d9f92cbfb20a7b1595f8e9c3f28-image.png" />

The table loads sorted by Severity descending by default. Each row represents a unique misconfiguration finding. The table includes the following columns:

<Callout icon="📘" theme="info">
  **Note:** The columns displayed in the table may vary based on the user's selection.
</Callout>

| Column                 | Description                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |
| **Policy Name**        | Name of the security policy or rule used to detect the configuration issue.                             |
| **Policy Description** | Description of the policy and the configuration requirement it enforces.                                |
| **Severity**           | Risk level assigned to the misconfiguration based on the potential security impact.                     |
| **Recommendation**     | Recommended remediation steps to correct the misconfiguration.                                          |
| **Resource Category**  | High-level category of the affected resource (e.g. Compute, Storage, Network).                          |
| **Resource Type**      | Specific type of cloud resource where the policy violation was detected.                                |
| **Resource**           | Display name or identifier of the affected resource.                                                    |
| **Resource ID**        | Unique cloud provider identifier for the resource.                                                      |
| **Resource Name**      | User-defined name assigned to the resource.                                                             |
| **Cloud Provider**     | Cloud platform where the resource is deployed (AWS, Azure, GCP).                                        |
| **Cloud Account**      | Cloud account containing the affected resource.                                                         |
| **Region / Location**  | Cloud region where the resource resides.                                                                |
| **Resource Group**     | Logical grouping used to organize resources within the cloud environment.                               |
| **Source**             | Origin of the policy or the detection rule (e.g., built-in policy, external framework, or custom rule). |
| **Actions**            | Per-row actions, including View Details.                                                                |

### Searching and Filtering Misconfigurations

Use the **Search** box to search by Resource ID or Resource Name. To narrow results by policy attributes, severity, or cloud scope, use the filter panel:

1. Click the **Filter** icon in the widget header.

2. Click **ADD+** and select a filter attribute. Supported attributes include Severity, Cloud Provider, Cloud Account, Region, Source, Resource Category, Resource Type, and Resource.

3. Select one or more values and click **Ok**. The table updates immediately.

![](https://files.readme.io/e558c8983696e9959cb1df00c02395e0b2335c00c63b8ff47a861ec0762e4049-image.png)

<br />

### Viewing Misconfiguration Details

1. Locate the misconfiguration finding you want to investigate.

2. Click **View Details** in the **Actions** column for that row. The misconfiguration detail view opens.

<Image align="center" caption="Misconfigurations tab with the View Details link highlighted in the Actions column" src="https://files.readme.io/86fa5615e415f98fe455401dbffe567ed202da381f17dd0157453bea8a9eb7ee-image.png" />

3. Review the detail view. It shows the policy violation information in different fields, including Policy Name, Policy Description, Severity, Source, Recommendation, and the affected resource details.

<Image align="center" caption="Misconfiguration detail view showing policy information, severity, source, recommendation, and affected resource fields" src="https://files.readme.io/62e0057710ed4a3a91116083f7a45329c526ca63e4e52a08816cd33abcd4d8b9-image.png" />

4. Click the back arrow to return to the Misconfigurations table.

<br />

## Shared Widget Features

### Widget Options Menu

Click the ⋮ icon in the top-right corner of the Infrastructure Explorers widget header to access widget-level actions. Available options include downloading the current tab's data, refreshing the widget, and other widget controls.

<Image align="center" caption="Infrastructure Explorers widget header with the ⋮ options menu open showing available actions" src="https://files.readme.io/c9e3f1404346fee21a7db8df5c9956f2698ef2c983aee242ceace8387e94a772-image.png" />

### Pagination

Each explorer tab displays up to 100 records per page. Use the pagination controls at the bottom of the table to move between pages. The total record count is shown above the table.

### Column Sorting

Click a sortable column header to sort the table in ascending or descending order. Click the same header again to reverse the sort direction. The active sort column is indicated by an arrow icon in the header.

<Callout icon="📘" theme="info">
  **Note:** Not all columns support sorting. Only columns with an arrow icon in the header can be sorted.
</Callout>

<br />

## Frequently Asked Questions

### Q: A finding I know exists is not appearing in the explorer. Where is it?

Security data reflects the most recent ingestion cycle, not a live stream. Navigate to **AppSecOps > Settings** to check the last successful scan timestamp. If the data is more than 24 hours old, contact your Test Customer 1 administrator to trigger a manual resync.

### Q: Can I export the data from any of the explorer tabs?

Yes. Click the **⋮** icon in the widget header, select **Download**, and choose **CSV** or **XLSX**. Exports are available from all three tabs and support up to 50,000 rows.

### Q: Why is my search not returning the results I expect?

Each tab's search operates on a fixed set of columns. Supported search columns are:

* **Vulnerabilities:** Issue ID, Finding ID, Resource ID, Resource Group, Resource Name
* **Threats:** Alert ID, Finding Type, Resource ID, Resource Name, ResourceType, Resource Category, Description
* **Misconfigurations:** Resource ID, Resource Name, Resource Category, Resource Type, Resource, Region/Location

### Q: Can I select multiple values for a single filter (e.g. Critical AND High severity)?

Yes. When you add a filter condition and open the value drop-down, select multiple values simultaneously, then click **Ok**. The table returns records matching any of the selected values.

### Q: Some rows in the Vulnerability Explorer have no EPSS value. Is this an error?

No. EPSS data may not be available for all CVEs, particularly older or less-tracked vulnerabilities. When EPSS is unavailable, the column is left empty. The CVSS score is always populated if the vulnerability has an NVD entry.

### Q: Why do some vulnerabilities show "NA" for the Issue ID or have no CVE assigned?

Not all infrastructure vulnerabilities are assigned a CVE (Common Vulnerabilities and Exposures) ID. The CVE system was originally designed for software installed and managed on-premises by the customer. Cloud provider findings — such as network reachability issues, IAM misconfigurations, and service-level exposures detected by tools like AWS Inspector — are identified and remediated directly by the cloud provider, meaning the customer has no software to patch. Because of this, the CVE inclusion rules do not apply, and no CVE ID is issued. These findings are still actionable and should be triaged based on their severity and risk score.

## Troubleshooting

### The Infrastructure Explorers widget is not visible on the Infrastructure Dashboard

**Cause:** The appropriate bundle may not be enabled, or your account does not have an AppSecOps role assigned.

**Solution:**

1. Navigate to **AppSecOps > Settings** and confirm that at least one cloud account is connected with a completed scan.
2. Ask your Tenant Admin to confirm the appropriate bundle is active for your organization.
3. Ask your Tenant Admin to confirm you have the appropriate roles and permissions assigned.
4. Log out and back in to refresh your session permissions.

If the widget is still not visible, contact Test Customer 1 support with your tenant ID, user email, and the bundle name shown in your account settings.

### The explorer table shows no data after applying a filter

**Cause:** The active filter conditions may match no ingested records, or a selected cloud account has no completed scan.

**Solution:**

1. Open the filter panel and review which conditions are active.
2. Remove all custom filters and confirm whether the unfiltered table shows data.
3. If the unfiltered table has data, re-apply filters one at a time to identify which condition produces the empty result.
4. If the unfiltered table is also empty, navigate to **AppSecOps > Settings** and confirm your connected accounts have completed a recent scan.

If the problem persists, contact Test Customer 1 support with your tenant ID, cloud account names, and the date of the last successful scan.

### CVE detail information is incomplete or missing fields

**Cause:** EPSS, Exploitability Metrics, and Impact Metrics are sourced from external databases. If a CVE has no external data, those fields will be blank.

**Solution:**

1. Wait for the next scheduled ingestion cycle. If the data is still blank after the cycle, raise a support ticket with the CVE IDs and your tenant ID.
2. If the missing field is Severity and the CVE is newly published, NVD may not yet have assigned a CVSS score. This is expected for CVEs in the analysis queue.

If the problem affects multiple CVEs, contact Test Customer 1 support with the CVE IDs and your tenant ID.
