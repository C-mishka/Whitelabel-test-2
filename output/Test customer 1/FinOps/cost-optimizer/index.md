---
title: Cost Optimizer
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: FinOps
---
## Introduction

The **cost optimizer** feature in Test Customer 1 has the ability to run systems in such a way to deliver business value at the lowest price point.

More specifically, cost optimization allows you to:

* **Implement Cloud Financial Management:** Build capability through knowledge building, programs, resources, and processes to become a cost-efficient organization.

* **Adopt a consumption model:** Pay only for the computing resources that you need and increase or decrease usage based on business requirements.

* **Measure overall efficiency:** Measure the business output of a workload and the costs associated with delivering it.

* **Stop spending money on undifferentiated heavy lifting:** AWS does the heavy lifting of data center operations like racking, stacking, and powering servers. It also removes the operational burden of managing operating systems and applications with managed services.

* **Analyze and attribute expenditure:** Identify the usage and cost of systems. Measure return on investment (ROI) and allow workload owners to optimize their resources and reduce costs.

## Optimization Types

You can improve your cloud costs and spending by using some of the following techniques to optimize cloud resource usage:

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Optimization Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        **Right Sizing**
      </td>

      <td>
        Evaluate the current selections of cloud instances against actual requirements based on their usage, and recommend the right selection of  instances that could help to reduce the overall costs incurred.

        * _Example:_* Let's assume that your current selection of a cloud instance is _t3a.xlarge_, and the usage of that instance shows that 2 CPU would be sufficient to run the operation. In this case, Test Customer 1 would recommend using a _t3a.large_ instance instead to help reduce the costs incurred.
      </td>
    </tr>

    <tr>
      <td>
        **Optimize Configuration**
      </td>

      <td>
        Recommends changing the existing configuration without changing the hardware. This change would not involve any new costs or spending for the customer, but would instead focus on enhancing the performance of the system.

        * _Example:_* Let's assume you have a cloud instance running on_M3 large_, and there is a new version of _M4 large_ available through a version update. The system will give a recommendation to update the instance to M4 large.
      </td>
    </tr>

    <tr>
      <td>
        **Schedule Recommendations**
      </td>

      <td>
        This feature will provide recommendations for performing start/stop operations on your VMs based on consistent patterns of no usage to help reduce the cost incurred. For more information, see [Schedule Recommendations](https://docs.corestack.io/v3.9.2/docs/schedule-recommendations).

        * _Example:_* Let's assume there's a VM which is not in use from 00:00 hrs. UTC to 05:00 hrs UTC, according to the usage report. The system will provide a recommendation that the VM be turned off during the times when it's not in use, which would likely reduce the cost of running that VM.
      </td>
    </tr>

    <tr>
      <td>
        **Manage Idle**
      </td>

      <td>
        Managing _idle_ instances entails Test Customer 1 providing recommendations to stop or shutdown any cloud instances that are consistently not in use, according to the usage data, to help reduce the costs incurred.

        * _Example:_* Assume that the CPU for one of your cloud instances has not been used more than X% over the last 30 days. The system will likely recommend to stop or shut down the instance.
      </td>
    </tr>

    <tr>
      <td>
        **Manage Orphaned**
      </td>

      <td>
        Any cloud resources that are still attached to others when they should have been deleted after their use are referred to as _Orphaned_ resources. Since these typically describe resources that are running without being tied to any specific operation, the system will generally recommend stopping or deleting these resources.

        * _Example:_* Consider a cloud instance created with a volume attached as a secondary resource. Sometime later, the cloud instance is deleted without also deleting the attached volume. In such a scenario, the volume which has not been deleted is considered “Orphaned”.
      </td>
    </tr>
  </tbody>
</Table>

## Cost Savings Calculation Logic

The cost savings calculation depends on the optimization policy type and the availability of cost data.

1. **Primary Cost Metric by Policy Type**
   * **Idle and Orphaned Policies:** Cost savings are calculated using **Billed Cost** as the primary metric.
   * **Rightsizing (Underutilized) and Optimize Configuration Policies:** Cost savings are calculated using **Unit Rate** as the primary metric.
2. **Fallback Mechanism**  
   When the primary cost metric is unavailable or insufficient, the system automatically switches to an alternate metric:
   * If **Billed Cost** is unavailable, the calculation falls back to **Unit Rate**.
   * If **Unit Rate** is unavailable, the calculation falls back to **Billed Cost**.
3. **Behavior Summary**
   * The system always calculates cost savings using the best available cost data.
   * This fallback mechanism ensures continuity and prevents gaps in savings estimation.

## Navigating Cost Optimizer options

The Cost Optimizer section is broken down into four sub-sections:

* **Dashboard**
* **Optimize Usage**
* **Optimize Rate**
* **Optimization Actions**

Click on any of these options in the left-nav menu to access these sections under _Cost Optimizer_.

<Image align="center" border={true} src="https://files.readme.io/1e3bd0f-image.png" className="border" />

To learn more about these sub-sections and their related features, please refer to the below links to review the user guides for each:

### Dashboard

* [Optimization Dashboard](doc:optimization-dashboard)

### Optimize Usage

1. [Right Sizing](doc:optimize-usage-rightsizing)
2. [Optimize Configuration](doc:optimize-usage-optimize-configuration)
3. [Schedule Recommendations](doc:optimize-usage-schedule-recommendations)
4. [Manage Idle](doc:optimize-usage-idle)
5. [Manage Orphaned](doc:optimize-usage-orphaned)

### Optimize Rate

* [Long Term Savings](doc:optimize-rate-long-term-savings)
* [License Benefits](doc:optimize-rate-license-benefits)

### Optimization Actions

* [Optimize Actions](doc:optimize-actions)

## ServiceNow Support

In **Cost Optimizer > Top Recommendations > Actions > Submit for approval**, you can create a change request in a ServiceNow account when a recommendation is submitted for approval.

Once approved, an automatic trigger will initiate the remediation action.

<Image align="center" border={true} src="https://files.readme.io/115c255-submit-snow.png" className="border" />
