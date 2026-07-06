---
title: Assessment Reports (old)
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: Assessments
---
# Introduction

The **Assessments Reports** are comprised of the *Workload Assessment Detailed Report, Workload Assessment Summary Report,* and *Workload Assessment Issue Report*.

* **Workload Assessment Detailed Report:** This report provides comprehensive details about all the best practices, violations, and recommendations based on the current state of assessment.
* **Workload Assessment Summary Report:** This report provides a high-level overview and perspective based on the current state of an assessment.
* **Workload Assessment Issue Report:** This report provides a high-level overview and perspective about all the violation resources based on the current state of an assessment.

# Viewing Assessment Reports

Perform the following steps to generate and view the Workload Assessment Report:

In the platform, navigate to **Assessments > Reports**.

<Image align="center" className="border" border={true} src="https://files.readme.io/5295c811d29326b06abd481d6e7801375e2afc2e0e4b179908e67d3ac326465f-image.png" />

To view a report, click on any of the following report names. Alternatively, you can click **View Report** corresponding to the report you would like to generate.

* **Workload Assessment Detailed Report**
* **Workload Assessment Summary Report**
* **Workload Assessment Issue Report**

Next, you need to apply filters.

## Applying Filters

To apply filters for the following fields, click the **downward arrow** and select an option. ***Selecting filters is required to view Assessment reports.***

<Image align="center" className="border" border={true} src="https://files.readme.io/6b88c8ae0e1cc280b6ced11c4ad62bffc2f9ff6b950b4ea4d2264da46c12b87f-image.png" />

**The filters include:**

* Workload
* Assessment
* Framework

> 📘 Note:
>
> The options in the **Workload** filter appear based on the **scenarios** explained below.
>
> **Scenario 1:**
>
> Users must first select an option in the *Workload* drop-down, based on which options are displayed in the *Assessment* drop-down list.
>
> If a workload has at least one active account associated with it, then it will appear in the *Workload* drop-down list. And if a workload does not have any active accounts associated with it, then it will not appear in the drop-down list.
>
> However, since workloads are versioned, if the latest version of the workload has disabled accounts, but an earlier version had valid accounts, then the older workload version will not be displayed in the *Workload* drop-down since only the release version of the workload is validated. 
>
> Note that the earlier version of the workload may also have active assessments.
>
> **Scenario 2:**
>
> For the selected workload, the *Assessment* filter shows the list of all assessments. Some *Assessment* filter options might be associated with an earlier version of the workload, and therefore might have all accounts disabled, but would still be displayed in the filter drop-down.
>
> However, on selecting such an *Assessment* option and going ahead with report generation, the report would not have any data since the accounts are disabled.

You can also apply optional filters for the **Workload Assessment Detailed Report,** which are *only available for this report*. 

<Image align="center" className="border" border={true} src="https://files.readme.io/ce54f0fd5a0d3ebb41ec6465dd3a18f9b7376da2b3c7ecdf6e47bfc99ad5e943-image.png" />

To apply optional filters, click **ADD+** and select one of the following fields:

* Best Practices Nature
* Best Practices Severity
* Best Practices Status
* Pillars

In the selected fields, click the **downward arrow** and select the relevant options, then click **OK**.

<Image align="center" className="border" border={true} src="https://files.readme.io/f6770fa41f79751c116f834fa3be86bb74d8c6522d694d2f63cfe532d50ced20-image.png" />

<br />

> 📘 Note:
>
> * Click **Select All** to select all the available options.
> * You can click the condition is to change it to ***is not*** .

Repeat the previous steps to add more conditional filters, if desired. Then click **Apply.**

<Image align="center" className="border" border={true} src="https://files.readme.io/5c394c8c5e39a5420fcecb94717940eeba1c5234c8219c00ad3db34cd51828de-ass-report-1.png" />

Once completed, the platform will start generating the report (this may take a few seconds).

## Navigating the Report

Once generated, users will be able to view the full details of the report. 

<Image align="center" className="border" border={true} src="https://files.readme.io/48e7ef96f3c927e67af75024c5fd64e959d23a51a1dedbb5fe332219fcd9ea05-image.png" />

The **Table of Contents** appears on the left side of the report and users can click a topic to directly go to the page related to it. Users can click the **eye symbol** to **hide/unhide** a particular section of the report.

Here are some other notable actions users can take within a Workload Assessment Report:

* Click the **Download** icon to download the report in PDF format.
* Click the **Preview** icon to get a preview of the report.
* Apply the **white labeling** feature to the report pages to view their specific logo.

# Report Details

After the report is generated, the details that can be viewed in each report are explained in the topics below.

## Workload Assessment Detailed Report

Details that can be viewed in the report are:

* **Workload Assessment Summary**
  * Summary of Questions
  * Summary by Best Practices
* **Workload Assessment Summary by Best Practices**
  * System Design
  * Operational Excellence
  * Security, Privacy, and Compliance
  * Reliability
  * Cost Optimization
  * Performance Optimization
* **Workload Assessment Details with Resources**
  * System Design

## Workload Assessment Summary Report

Details that can be viewed in the report are:

* Question Status by Pillar
* Best Practice Status by Pillar
* Number of Questions
* Number of Best Practices
* Summary of Resource Violations

## Workload Assessment Issue Report

Details that can be viewed in the report are:

* Workload Assessment Issue Report
