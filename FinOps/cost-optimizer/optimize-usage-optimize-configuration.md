---
title: Optimize Usage - Optimize Configuration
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

The **Optimize Configuration** feature allows users to apply custom configuration rules and/or changes to their cloud resources to benefit form potential cost savings based on recommendations calculated by the platform.

To access this section of the Optimize Usage page, navigate to **Cost > Cost Optimizer  > Optimize Usage** then click on the **Optimize Configuration** tab.

<Image align="center" className="border" border={true} src="https://files.readme.io/7096c5e-cost-optimizer-optimize-usage-optimize-configuration-dashboard-highlight.png" />

## Optimize Configuration

The **Optimize Configuration** tab includes includes custom rules which can be executed to help reduce costs. This can include changing the instance type, increasing the size, and more. 

1. Click **Optimize Configuration**. The rules will execute and the cost will subsequently be calculated. The policies will run and the recommendations will appear.\
   This section will show you cloud accounts and resources that might benefit from custom rules after the platform runs policies to calculate the potential cost savings.

**For example:** as shown below, there are two **Recommendations** and three **Impacted Resources**. 

<Image align="center" className="border" border={true} src="https://files.readme.io/b1d2b52-image.png" />

Click **Action**. The cloud account details will appear.

<Image align="center" className="border" border={true} src="https://files.readme.io/2613bae-image.png" />

In the below example, the two recommendations are:

* For **Resource Type** RDS, the cost saving is $73.54 and the **Optimization Type** is Config. It takes any actions based on rules to save cost. 
* For **Resource Type** Lambda,  the cost saving is $26.43 and the **Optimization Type** is Config.

<Image align="center" className="border" border={true} src="https://files.readme.io/bbaeea7-image.png" />

Clicking again on the **Action** icon will open a view that presents users with an overview of the recommended configuration change(s), other metrics to review, and actions users to take to address it.

<Image align="center" className="border" border={true} src="https://files.readme.io/692ec4b-image.png" />
