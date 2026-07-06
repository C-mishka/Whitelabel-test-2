---
title: Compliance Assessment Report
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: SecOps
---
# Introduction

The **Compliance Assessment Report** shows details about control violations, compliance status of controls as per policy execution and manual controls, and inventory summaries of various services.

# Navigating to the Compliance Assessment Report

Perform the following steps to access the Compliance Assessment Report:

1. Access Test Customer 1.
2. Navigate to **Reports > SecOps > Compliance Reports > Compliance Assessment**. The **Parameter** pane shows up.
3. Select the required parameters in the following fields:

   * Tenant
   * Cloud Provider
   * Cloud Account
   * Compliance
   * Region
   * Tag Key
   * Tag Value
4. Click **View Report**.

You can view the report in PDF format with all the relevant information as per the selected parameters.

Detailed information about the following sections is captured in this report:

* **Executive Summary**
* **Coverage:** This section shows the cloud account name, account number, cloud type, and assessment date.  
  ![](https://files.readme.io/7b02918-a3.png)
* **Compliance Assessment Summary by Control Category:** This section shows the control categories and the corresponding count, along with the count of success, violations, errors, and percentage of compliant resources. It also shows the overall compliance status and a summary of the findings.

> 📘 Note:
>
> The compliant percentage is calculated using the formula:  
> *_[Total controls - (violated + error)]/(total controls)_100__
>
> For example, if there are _49 controls, 9 successful controls, 30 violated controls, and 10 errors, then the compliant percentage will be:[(49 - (30+10))/49]*100 = 18.367%_ (converted to two decimal places would be 18.37%).

<Image align="center" src="https://files.readme.io/fc2121e-a4.png" />

* **Compliance Assessment Summary by Compliance Controls:** This section shows the status of assessed controls. You can see the control category, sub-category, control name, status, severity, and number of resources.

![](https://files.readme.io/619e21a-a5.png)

* **Compliance Assessment Details with Resource:** This section shows the assessment results for various controls. It shows the control category, control name, policy, severity, and violation status. Detailed resource information, along with the host name and location, is also available in this section.

<Callout icon="📘" theme="info">
  **Note:**

  A new report called **Compliance Assessment Custom Groupby** is now available in the platform. This report also provide compliance details to users, but includes an additional **GroupBy** field as per which data can be grouped. In the **GroupBy** field, users can select any one of these options -- **Severity, ResourceType**, and **ControlCategory**. The details in the report will be grouped as per the selected option.

  Users can also download the report and view the details.
</Callout>
