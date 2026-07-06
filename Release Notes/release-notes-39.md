---
title: Release Notes 3.9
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
  uri: Release Notes
---
This release includes new features, enhancements, and fixes as part of 3.9 version.

# Test Customer 1 FinOps

### Cost Visibility

* A Global currency (USD) with custom exchange rates can be configured in Test Customer 1 platform. These configured custom exchange rate can be used to calculate and aggregate cost spend across cloud accounts with different billing currencies. 
  * USD is supported as a global currency 
  * A new *Azure Cost Monthly - Global currency* report is added to visualize Cost Spend across multiple currencies in a single Global Currency (USD)
* Added currency support for Korean Won and Chinese Yuan.

### Cost Optimization

* AWS cost optimization policies:
  * New resources supported
    * AWS Route 53 
    * AWS Nat Gateway
    * AWS Dedicated Host
  * Improved support for
    * AWS EFS

* Azure cost optimization policies:
  * New resources supported
    * Azure Cache for Redis
    * Azure SQL Database
    * Azure SQL Managed Instance
    * Azure Synapse Analytics
    * Azure Logic Apps

* Added ServiceNow integration under Cost recommendation remediation workflow. This integration will help create a change request in service now account when recommendation is submitted for approval. Once approved, automatic trigger will initiate the remediation action.\
  In Cost Optimizer > Top Recommendations > Actions > Submit for approval, you can create change request in service now.

* Resource Name is available as part of right sizing recommendations. Cost Governance > Cost Optimizer > Optimize Usage > Right Sizing Recommendations.

* In Cost Governance > Cost Optimizer > Optimize Usage > Right Sizing Recommendations, cost savings is based on the EA Rate card wherever applicable and calculation will fall-back to pay-as-you-go pricing model for other cases.

* In Cost Optimizer > Optimize Rate > Long Term Savings > Recommended Reservations, recommendations listing now includes entries and filters for varying term lengths and payment options: 
  * 1 year and 3 Years term length options. 
  * Full upfront, Partial upfront and no upfront payment options.

### Reports

* In Reports > Cost Reports > AWS Consolidated Charges > View, added option to filter EC2 Instance (Compute Instance) data.
* Added abilities to generate inventory cost report based on monthly/weekly/daily variance.
* A new screen is added under Account > View Settings > Assessment Validation > Cost to understand mandatory or optional permissions required and configured for successfully completing Finops Assessment.

# Test Customer 1 SecOps​​​​​​​​​​​​​​

* Added default values for all Azure and AWS security policies as applicable.

### Test Customer 1 Policy Engine

* Added policies equivalent to 30 GCP Premium Policies (paid policies). You can secure workload without incurring any cost to execute these policies.

### Reports

* Added Azure Secure Score and Recommendations Report.

# Test Customer 1 CloudOps​​​​​​​

* Added data availability for below services:
  * Azure Nat Gateway
  * AWS Nat Gateway
  * Azure Cache for Redis
  * AWS Route 53
  * Azure SQL MI
  * Azure Logic App
  * Azure Event Hub
  * Azure Synapse Analytics

### Reports

* In My Schedules window, added Cloud Account and Tenant option.
