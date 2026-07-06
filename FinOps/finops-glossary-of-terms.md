---
title: FinOps Glossary of Terms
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
# Introduction

Version 5.0 offers a comprehensive filter glossary for dashboards and billing inventory that categorizes, organizes, and tracks costs across multi-cloud environments. The platform-specific filters utilize platform-defined attributes for efficient cost management. 

These attributes are shown in both multi-cloud and cloud provider-specific dashboards, enabling users to manage their accounts effectively.

<HTMLBlock>{`
<style>
  .content-toc {
    display: none !important;
  }
  .content-body {
    max-width: none !important;
    width: 100% !important;
}
</style>
`}</HTMLBlock>

# Platform-Specific Filters

Platform-defined attributes used to categorize, organize, and track costs across multi-cloud environments.

<Table>
  <thead>
    <tr>
      <th>
        Attribute




        (as Shown in MULTI CLOUD Dashboards)
      </th>

      <th>
        Attribute




        ( as Shown in Cloud Provider Specific Dashboards)
      </th>

      <th>
        Description
      </th>

      <th>
        Filter Type
      </th>

      <th>
        Possible Values




        (Examples)
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Account Status
      </td>

      <td>
        Account Status
      </td>

      <td>
        Indicates whether a cloud account is active, inactive, or Not-Onboarded within the platform.
      </td>

      <td>
        Platform
      </td>

      <td>
        Active, Inactive, Not-Onboarded, Retired
      </td>
    </tr>

    <tr>
      <td>
        Cloud Account Tag Key
      </td>

      <td>
        Cloud Account Tag Key
      </td>

      <td>
        Represents custom metadata labels applied at the cloud account level for cost tracking.
      </td>

      <td>
        Platform
      </td>

      <td>
        User-defined tag keys (Project, Department, Environment)
      </td>
    </tr>

    <tr>
      <td>
        Cloud Account Tag Value
      </td>

      <td>
        Cloud Account Tag Value
      </td>

      <td>
        The value assigned to a cloud account tag key, defining specific categorization.
      </td>

      <td>
        Platform
      </td>

      <td>
        User-defined tag key values pairs  (Department : Marketing, Environment : Production)
      </td>
    </tr>

    <tr>
      <td>
        Tenant Tag Key
      </td>

      <td>
        Tenant Tag Key
      </td>

      <td>
        Represents metadata tags used for tracking costs in the platform’s multi-tenant model.
      </td>

      <td>
        Platform
      </td>

      <td>
        User-defined tenant tag keys
      </td>
    </tr>

    <tr>
      <td>
        Tenant Tag Key Value
      </td>

      <td>
        Tenant Tag Key Value
      </td>

      <td>
        The value associated with a tenant tag key.
      </td>

      <td>
        Platform
      </td>

      <td>
        User-defined tenant tag key and its values
      </td>
    </tr>

    <tr>
      <td>
        Resource Category
      </td>

      <td>
        AWS – Usage Type  

        Azure – Meter  

        GCP – SKU Description  

        OCI – SKU Name
      </td>

      <td>
        * \*AWS - Usage Type:\*\* Categorizes cloud resources meters into predefined groups for cost tracking.  
        * \*Mapping in Cloud Providers:\*\* AWS - UsageType; Azure – Meter Name  ; GCP – SKU Description; OCI – SKU Name
      </td>

      <td>
        Platform
      </td>

      <td>
        BoxUsage:t2.medium, Azure VM protected instances etc.
      </td>
    </tr>

    <tr>
      <td>
        Tag Status
      </td>

      <td>
        Tag Status
      </td>

      <td>
        Identifies whether a resource has proper tagging or is missing key metadata.
      </td>

      <td>
        Platform
      </td>

      <td>
        Tagged, Untagged
      </td>
    </tr>

    <tr>
      <td>
        Time Range
      </td>

      <td>
        N/A
      </td>

      <td>
        Enables users to select time period to retrieve the data. This has many presets for easy consumption as well as well as multiple modes to help retrieve based on usage charge period ( Calendar Mode), Billing charge period ( Billing Mode) and Fiscal charge period ( Fiscal Mode). Also allows custom time range in calendar mode.
      </td>

      <td>
        Platform
      </td>

      <td>
        * \*Calendar Mode ( Charge Period)\*\*: Many presets from today, yesterday…previous 3 years and custom time range.  
        * \*Fiscal Mode\*\*: Only Presets , no custom range. Fiscal months, quarters, half year and years.  
        * \*Billing Mode ( Billing Period)\*\* Presets at Monthly granularity.  

        Current month, Previous month, previous 3 months, Current Quarter, Previous Quarter.
      </td>
    </tr>

    <tr>
      <td>
        Granularity
      </td>

      <td>
        Granularity
      </td>

      <td>
        N/A
      </td>

      <td>
        Platform
      </td>

      <td>
        Day, Month, Year
      </td>
    </tr>

    <tr>
      <td>
        Cloud Provider
      </td>

      <td>
        Cloud Provider
      </td>

      <td>
        A Provider is an entity that makes the resources or services available for purchase. It is commonly used for cost analysis and reporting scenarios.
      </td>

      <td>
        FOCUS
      </td>

      <td>
        AWS, Azure, GCP, OCI
      </td>
    </tr>
  </tbody>
</Table>

# Multi-Cloud FOCUS Filters

Filters aligned with the FOCUS FinOps framework, providing a standardized approach to cost and resource tracking across multi-cloud environments.

<Table>
  <thead>
    <tr>
      <th>
        Attribute




        (as Shown in MULTI CLOUD Dashboards)
      </th>

      <th>
        Attribute




        ( as Shown in Cloud Provider Specific Dashboards)
      </th>

      <th>
        Description
      </th>

      <th>
        Filter Type
      </th>

      <th>
        Possible Values




        (Examples)
      </th>

      <th>
        Use Cases & Insights
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Billing Currency
      </td>

      <td>
        Billing Currency
      </td>

      <td>
        Billing currency is an identifier that represents the currency that a charge for resources or services was billed in.  

        Billing Currency is commonly used in scenarios where costs need to be grouped or aggregated.
      </td>

      <td>
        FOCUS
      </td>

      <td>
        USD, INR,AUD, CAD etc
      </td>

      <td>
        N/A
      </td>
    </tr>

    <tr>
      <td>
        Cost Metrics
      </td>

      <td>
        Cost Metrics ( Values depend on dashboard type – see values)
      </td>

      <td>
        N/A
      </td>

      <td>
        N/A
      </td>

      <td>
        Multi Cloud (FOCUS) – Billed Cost, List Cost, Effective Cost, Contracted Cost  

        * \*AWS:\*\* Unblended, NetUnblended, Amortized, Net Amortized, List Cost, Contracted Cost  
        * \*Azure:\*\* Actual Cost, Amortized Cost , Retail Cost, Contracted Cost   
        * \*GCP :\*\* Cost, Effective Cost, List Cost, Contracted Cost  
        * \*OCI:\*\* Cost, Attributed Cost, Contracted.  

        **See Appendix B for definitions**
      </td>

      <td>
        N/A
      </td>
    </tr>

    <tr>
      <td>
        Availability Zone
      </td>

      <td>
        AWS - Availability Zone\
        Azure - Availability Zone\
        GCP – Zone\
        OCI – N/A.
      </td>

      <td>
        An availability zone is a provider-assigned identifier for a physically separated and isolated area within a Region that provides high availability and fault tolerance. Availability Zone is commonly used for scenarios like analyzing cross-zone data transfer usage and the corresponding cost based on where resources are deployed.  

        * \*Mapping in Cloud Providers Specific Dashboards:\*\* AWS - Availability Zone; Azure - Availability Zone ; GCP - Zones ; OCI - Availability Domain.  
        * \*OCI:\*\* For OCI, Availability Zone is not yet processed. For Azure, it is available in specific cases. For AWS and GCP, it may be supported.
      </td>

      <td>
        FOCUS
      </td>

      <td>
        us-east-1a, eu-west-3b, ap-south-1c
      </td>

      <td>
        * \*Engineering & FinOps:\*\* Optimize cost by distributing workloads across lower-cost AZs.
      </td>
    </tr>

    <tr>
      <td>
        Charge Category
      </td>

      <td>
        AWS - Charge Type\
        Azure - Charge Type\
        GCP - Cost Type\
        OCI - N/A
      </td>

      <td>
        A Charge Category is the highest level classification for the type of charge that the billing row represents. The Charge Category is commonly used to identify prepaid purchases separately from usage-based charges or to separate charges that may require special handling from regular usage.  

        * \*Mapping in Cloud Providers:\*\* AWS - Charge Type; Azure - Charge Type  ; GCP - Cost Type ; OCI - N/A
      </td>

      <td>
        FOCUS
      </td>

      <td>
        Adjustment, Purchase, Tax, Usage. Each Category for easy of use it is further broken down by what these would be called in Cloud Provider.  

        Example: Adjustment in AWS has values Credit, Refund.  

        **Breakdown of each mapping is provided in the table in Appendix A.**
      </td>

      <td>
        * \*Finance & Procurement:\*\* Analyze cost breakdown by category for budgeting.
      </td>
    </tr>

    <tr>
      <td>
        Pricing Category
      </td>

      <td>
        AWS –Purchase Option\
        Azure – Pricing Model\
        GCP – N/A\
        OCI - N/A
      </td>

      <td>
        Pricing Category describes the pricing model used for a charge at the time of use or purchase. It can be useful for distinguishing between charges incurred at the list unit price (on-demand) or a reduced price (Spot, Reservation, etc.) and exposing optimization opportunities, like increasing commitment-based discount coverage.  

        * \*Mapping in Cloud Providers:\*\* AWS – Product/Purchase Option ( Purchase Option) ; Azure – Pricing Model  ; GCP – N/A; OCI - N/A
      </td>

      <td>
        FOCUS
      </td>

      <td>
        On-Demand, Reserved, Spot, Savings Plan
      </td>

      <td>
        * \*Procurement:\*\* Choose the most cost-effective pricing model based on past trends.
      </td>
    </tr>

    <tr>
      <td>
        Publisher
      </td>

      <td>
        AWS – Legal Entity\
        Azure –Publisher Name\
        GCP – Seller Name\
        OCI - N/A
      </td>

      <td>
        A Publisher is an entity that produces the resources or services that were purchased. It is commonly used for cost analysis and reporting scenarios.  

        * \*Mapping in Cloud Providers:\*\* AWS – Legal Entity ; Azure –Publisher Name ; GCP – Seller Name; OCI - N/A
      </td>

      <td>
        FOCUS
      </td>

      <td>
        Amazon Web Services, Inc; Microsoft, Google, AppDynamics, Inc.
      </td>

      <td>
        * \*Finance & Leadership:\*\* Compare cloud provider costs for vendor negotiation.
      </td>
    </tr>

    <tr>
      <td>
        Region ID
      </td>

      <td>
        AWS – Region ID\
        Azure – Location\
        GCP – Location\
        OCI – Region ID
      </td>

      <td>
        A Region ID is a provider-assigned identifier for an isolated geographic area where a resource is provisioned, or a service is provided. The region is commonly used for scenarios like analyzing cost and unit prices based on where resources are deployed. <br /><br />Mapping in Cloud Providers : AWS – Region ID; Azure –Resource Location/Location; GCP – Region/Location.Region; OCI - Region
      </td>

      <td>
        FOCUS
      </td>

      <td>
        us-east-1, eu-west-2, ap-south-1
      </td>

      <td>
        * \*Leadership & Engineering:\*\* Optimize footprint by evaluating regional costs.
      </td>
    </tr>

    <tr>
      <td>
        Service Name
      </td>

      <td>
        AWS - Product Code\
        Azure -Consumed Service\
        GCP – Service\
        OCI - Service
      </td>

      <td>
        A service represents an offering that can be purchased from a provider (e.g., AmazonEC2,Microsoft.Compute). A service offering can include various types of usage or other charges. For example, a cloud database service may include compute, storage, and networking charges.  

        The Service Name is a display name for the offering that was purchased. The Service Name is commonly used for scenarios like analyzing aggregate cost trends over time and filtering data to investigate anomalies.  

        * \*Mapping in cloud provider - AWS:\*\* Product Code; Azure : Consumed Service ; GCP - Service;  OCI - Service
      </td>

      <td>
        FOCUS
      </td>

      <td>
        AmazonEC2, Microsoft.Compute, GoogleCloudSQL, OCICompute
      </td>

      <td>
        * \*FinOps & Engineering: \*\*Identify cost distribution per service across providers.
      </td>
    </tr>

    <tr>
      <td>
        SKU ID
      </td>

      <td>
        AWS -Product SKU\
        Azure -SKU ID\
        GCP – SKU ID\
        OCI – Product SKU
      </td>

      <td>
        A SKU ID is a unique identifier that defines a provider-supported construct for organizing properties that are common across one or more SKU Prices.  

        SKU ID can be referenced on a catalog or price list published by a provider to look up detailed information about the SKU. The composition of the properties associated with the SKU ID may differ across providers. Some providers may not support the SKU construct and instead associate all such properties directly with the SKU Price.  

        SKU ID is commonly used for analyzing cost based on SKU-related properties above the pricing constructs.  

        * \*Mapping in cloud provider - AWS:\*\* Product SKU; Azure : SKU Id; GCP – SKU Id;  OCI – Product SKU
      </td>

      <td>
        FOCUS
      </td>

      <td>
        Provider-specific SKU values
      </td>

      <td>
        * \*Procurement:\*\* Validate pricing for invoice and chargeback accuracy.
      </td>
    </tr>

    <tr>
      <td>
        Tag Key
      </td>

      <td>
        Tag Key
      </td>

      <td>
        A metadata label used to categorize cloud resources for cost tracking.
      </td>

      <td>
        FOCUS
      </td>

      <td>
        User-defined tag keys  

        Tag Key is Owner, Environment, Department, Application
      </td>

      <td>
        * \*FinOps & Engineering:\*\* Group resources by project, department, or business unit.
      </td>
    </tr>

    <tr>
      <td>
        Tag Value
      </td>

      <td>
        Tag Value
      </td>

      <td>
        The value assigned to a Resource Tag Key, defining specific categorization.
      </td>

      <td>
        FOCUS
      </td>

      <td>
        User-defined tag values  

        Tag Key is Owner and Value is UserName
      </td>

      <td>
        * \*Procurement & Engineering:\*\* Track department-level spending accurately.
      </td>
    </tr>
  </tbody>
</Table>

# Cloud Provider-Specific Filters

Filters that are unique to AWS, Azure, GCP, or OCI and follow the respective cloud provider's billing terminology. These are available in the Multi-Cloud Dashboard as well and can be used to filter data for that cloud provider.

<Table>
  <thead>
    <tr>
      <th>
        Attribute




        (as Shown in MULTI CLOUD Dashboards)
      </th>

      <th>
        Attribute




        ( as Shown in Cloud Provider Specific Dashboards)
      </th>

      <th>
        Description
      </th>

      <th>
        Filter Type
      </th>

      <th>
        Possible Values




        (Examples)
      </th>

      <th>
        Use Cases & Insights
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Billing Entity (AWS Only)
      </td>

      <td>
        Billing Entity (AWS Only)
      </td>

      <td>
        Identifies whether the charge is from AWS Marketplace or an AWS service.
      </td>

      <td>
        Cloud Provider Specific (AWS Only)
      </td>

      <td>
        AWS Marketplace, AWS Service Charges
      </td>

      <td>
        * \*Finance: \*\*Separate AWS Marketplace expenses from core AWS service costs.
      </td>
    </tr>

    <tr>
      <td>
        Operation (AWS Only)
      </td>

      <td>
        Operation (AWS Only)
      </td>

      <td>
        Represents an AWS API operation that triggered the charge.
      </td>

      <td>
        Cloud Provider Specific (AWS Only)
      </td>

      <td>
        RunInstances, CreateVolume, DataTransfer-Out
      </td>

      <td>
        * \*Engineering:\*\* Identify cost spikes from specific AWS operations.
      </td>
    </tr>

    <tr>
      <td>
        Product Family (AWS Only)
      </td>

      <td>
        Product Family (AWS Only)
      </td>

      <td>
        Represents a broad AWS service category, such as Compute, Storage, or Database.
      </td>

      <td>
        Cloud Provider Specific (AWS Only)
      </td>

      <td>
        Compute, Storage, Database, Analytics
      </td>

      <td>
        * \*Leadership:\*\* Identify the highest-spending AWS service category.
      </td>
    </tr>

    <tr>
      <td>
        Pricing Purchase Option (AWS Only)
      </td>

      <td>
        Pricing Purchase Option (AWS Only)
      </td>

      <td>
        How an AWS service was purchased (Upfront, Partial, or No Upfront).
      </td>

      <td>
        Cloud Provider Specific (AWS Only)
      </td>

      <td>
        All Upfront, Partial Upfront, No Upfront
      </td>

      <td>
        * \*Finance & Procurement:\*\* Analyze upfront vs. partial reserved instance purchases.
      </td>
    </tr>

    <tr>
      <td>
        Service Code (AWS Only)
      </td>

      <td>
        Service Code (AWS Only)
      </td>

      <td>
        A unique AWS service identifier used for billing.
      </td>

      <td>
        Cloud Provider Specific (AWS Only)
      </td>

      <td>
        AmazonEC2, AmazonS3, AWSLambda
      </td>

      <td>
        * \*FinOps & Procurement:\*\* Identify AWS services consuming the most cost.
      </td>
    </tr>

    <tr>
      <td>
        Meter Sub Category (Azure Only)
      </td>

      <td>
        Meter Sub Category (Azure Only)
      </td>

      <td>
        Further breakdown of Azure service usage, such as VM tiers or storage classes.
      </td>

      <td>
        Cloud Provider Specific (Azure Only)
      </td>

      <td>
        Standard, Premium, HDD, SSD
      </td>

      <td>
        * \*Engineering:\*\* Optimize Azure service tiers for cost savings.
      </td>
    </tr>

    <tr>
      <td>
        Resource Group (Azure Only)
      </td>

      <td>
        Resource Group (Azure Only)
      </td>

      <td>
        Logical grouping of Azure resources for cost allocation.
      </td>

      <td>
        Cloud Provider Specific (Azure Only)
      </td>

      <td>
        Rg-1, rg-2
      </td>

      <td>
        * \*Finance:\*\* Allocate Azure costs per project or business unit.
      </td>
    </tr>
  </tbody>
</Table>

# Additional Fields (Multi-Cloud FOCUS and Cloud Provider-Specific)

These filters provide extra metadata to enhance cloud billing and usage analysis across multi-cloud environments. These are available under the *Additional Fields* option in *Filters and Group Bys*. Many of them are cloud-specific but have been defined as additional fields as these are less frequently used.

<Table>
  <thead>
    <tr>
      <th>
        Attribute (as Shown in MULTI CLOUD Dashboards)
      </th>

      <th>
        Attribute ( as Shown in Cloud Provider Specific Dashboards)
      </th>

      <th>
        Description
      </th>

      <th>
        Filter Type ( applies to one specific or all clouds)
      </th>

      <th>
        Possible Values (Examples)
      </th>

      <th>
        Use Cases & Insights
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Attachment Type (AWS Only)
      </td>

      <td>
         Attachment Type (AWS Only)
      </td>

      <td>
        Defines the type of attachment for AWS resources (e.g., network interfaces, volumes).
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        Network Interface, EBS Volume, IAM Role
      </td>

      <td>
        * \*Engineering:\*\* Track how resources are attached to instances.
      </td>
    </tr>

    <tr>
      <td>
        Benefit Name (Azure Only)
      </td>

      <td>
        Benefit Name (Azure Only)
      </td>

      <td>
        The name of an Azure cost-saving benefit, such as Reserved Instances or Savings Plans.
      </td>

      <td>
        Cloud Provider Specific (Azure)
      </td>

      <td>
        Azure RI, Azure Savings Plan
      </td>

      <td>
        * \*Procurement:\*\* Track Azure cost benefits applied to cloud spend.
      </td>
    </tr>

    <tr>
      <td>
        Charge Frequency
      </td>

      <td>
        AWS - Bill Type\
        Azure – Billing Frequency\
        GCP - N/A \
        OCI - N/A
      </td>

      <td>
        Charge Frequency indicates how often a charge will occur. Along with the charge period related columns, the Charge Frequency is commonly used to understand recurrence periods (e.g., monthly, yearly), forecast upcoming charges, and differentiate between one-time and recurring fees for purchases.  

        * \*Mapping in Cloud Providers:\*\* AWS - Bill Type; Azure - Billing Frequency   ; GCP - N/A  ; OCI - N/A
      </td>

      <td>
        FOCUS
      </td>

      <td>
        Hourly, Monthly, Annual
      </td>

      <td>
        * \*Finance:\*\* Analyze recurring vs. one-time charges.
      </td>
    </tr>

    <tr>
      <td>
        Commitment Discount Category
      </td>

      <td>
        N/A
      </td>

      <td>
        Commitment Discount Category indicates whether the commitment-based discount identified in the CommitmentDiscountId column is based on usage quantity or cost (aka “spend”).  

        * \*Values:\*\* Spend , Usage  

        Example: Savings plan in AWS and Azure are Spend based discounts vs Reservations which are Usage Based.
      </td>

      <td>
        FOCUS
      </td>

      <td>
        Spend, Usage
      </td>

      <td>
        * \*Finance:\*\* Track cost savings based on commitments.
      </td>
    </tr>

    <tr>
      <td>
        Commitment Discount ID
      </td>

      <td>
        AWS - Savings Plan/ Reservation  ARN\
        Azure - Benefit ID\
        GCP - N/A \
        OCI - N/A
      </td>

      <td>
        A Commitment Discount ID is the identifier assigned to a commitment-based discount by the provider. Commitment Discount ID is commonly used for scenarios like chargeback for commitments and savings per commitment-based discount.  

        * \*Mapping in Cloud Providers:\*\* AWS - Savings Plan/Reservation  ARN; Azure - Benefit Id ; GCP - N/A  ; OCI - N/A
      </td>

      <td>
        FOCUS
      </td>

      <td>
        Unique Discount ID values
      </td>

      <td>
        * \*Finance:\*\* Validate billing data against reserved commitment records.
      </td>
    </tr>

    <tr>
      <td>
        Commitment Discount Type
      </td>

      <td>
        Not Available
      </td>

      <td>
        Commitment Discount Type is a provider-assigned name to identify the type of commitment-based discount applied.  

        * \*Filter Values:\*\* Savings Plan , Reserved Instances ( RI)
      </td>

      <td>
        FOCUS
      </td>

      <td>
        Savings Plan, Reserved Instances(RI)
      </td>

      <td>
        * \*Procurement:\*\* Optimize upfront cost commitments.
      </td>
    </tr>

    <tr>
      <td>
        Consumed Unit
      </td>

      <td>
        AWS - Pricing Unit\
        Azure - Unit of Measure\
        GCP - Usage Unit\
        OCI - Usage Unit
      </td>

      <td>
        The Consumed Unit represents a provider-specified measurement unit indicating how a provider measures usage of a given SKU associated with a resource or service.  

        Consumed Unit complements the Consumed Quantity metric. It is often listed at a finer granularity or over a different time interval when compared to Pricing Unit (complementary to Pricing Quantity), and focuses on resource and service consumption, not pricing and cost.  

        * \*Mapping in Cloud Providers:\*\* AWS - Pricing Unit; Azure - Unit of Measure/Unit Type(CSP) ; GCP - Usage Unit ; OCI - Usage Unit
      </td>

      <td>
        FOCUS
      </td>

      <td>
        GB, vCPU-Hours, Requests, IOPS
      </td>

      <td>
        * \*Engineering:\*\* Analyze service usage based on measured units.
      </td>
    </tr>

    <tr>
      <td>
        Database Engine (AWS Only)
      </td>

      <td>
        Database Engine (AWS Only)
      </td>

      <td>
        Specifies the type of database engine for AWS RDS and similar services.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        MySQL, PostgreSQL, SQL Server, Aurora
      </td>

      <td>
        * \*Engineering:\*\* Track cloud database usage trends.
      </td>
    </tr>

    <tr>
      <td>
        Deployment Option (AWS Only)
      </td>

      <td>
        Deployment Option (AWS Only)
      </td>

      <td>
        Identifies the deployment model for AWS services.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        Single-AZ, Multi-AZ, Serverless
      </td>

      <td>
        * \*Engineering:\*\* Optimize deployment models for cost-efficiency.
      </td>
    </tr>

    <tr>
      <td>
        Instance Type (AWS Only)
      </td>

      <td>
        Instance Type (AWS Only)
      </td>

      <td>
        The compute instance type used in AWS services.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        t3.medium, m5.large, c5.xlarge
      </td>

      <td>
        * \*Procurement:\*\* Analyze compute instance utilization.
      </td>
    </tr>

    <tr>
      <td>
        Operating System (AWS Only)
      </td>

      <td>
        Operating System (AWS Only)
      </td>

      <td>
        Identifies the OS type for virtual machines and compute services.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        Windows, Linux, Red Hat, SUSE
      </td>

      <td>
        * \*Finance:\*\* Track OS-based licensing costs.
      </td>
    </tr>

    <tr>
      <td>
        Plan Name (Azure Only)
      </td>

      <td>
        Plan Name (Azure Only)
      </td>

      <td>
        Marketplace Plan Name
      </td>

      <td>
        Cloud Provider Specific (Azure)
      </td>

      <td>
        Private, Standard, Per Node etc
      </td>

      <td>
        * \*Finance & Procurement:\*\* Compare costs across Azure pricing models.
      </td>
    </tr>

    <tr>
      <td>
        Publisher Type (Azure Only)
      </td>

      <td>
        Publisher Type (Azure Only)
      </td>

      <td>
        Defines the type of publisher in Azure Marketplace transactions.
      </td>

      <td>
        Cloud Provider Specific (Azure)
      </td>

      <td>
        Microsoft, Third-party ISV
      </td>

      <td>
        * \*Finance:\*\* Track marketplace expenses.
      </td>
    </tr>

    <tr>
      <td>
        Reservation Start Time ( AWS Only)
      </td>

      <td>
        Reservation Start Time ( AWS Only)
      </td>

      <td>
        The start date and time of a Reserved Instance or Savings Plan.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        Timestamp values (YYYY-MM-DD HH:mm:ss)
      </td>

      <td>
        * \*Finance:\*\* Track when reserved savings begin.
      </td>
    </tr>

    <tr>
      <td>
        Reservation End Time (AWS Only)
      </td>

      <td>
        Reservation End Time (AWS Only)
      </td>

      <td>
        The end date and time of a Reserved Instance or Savings Plan.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        Timestamp values (YYYY-MM-DD HH:mm:ss)
      </td>

      <td>
        * \*Procurement:\*\* Plan for renewal or modifications.
      </td>
    </tr>

    <tr>
      <td>
        Reservation Modification Status (AWS Only)
      </td>

      <td>
        Reservation Modification Status (AWS Only)
      </td>

      <td>
        Used to filter or show whether the RI lease was modified or if it is unaltered.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        N/A
      </td>

      <td>
        N/A
      </td>
    </tr>

    <tr>
      <td>
        Storage Class (AWS Only)
      </td>

      <td>
        N/A
      </td>

      <td>
        The storage tier used for an AWS storage service.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        Standard, Infrequent Access, Glacier, Deep Archive
      </td>

      <td>
        * \*Finance:\*\* Optimize storage cost allocation.
      </td>
    </tr>

    <tr>
      <td>
        Tenancy (AWS Only)
      </td>

      <td>
        N/A
      </td>

      <td>
        Defines whether an AWS EC2 instance runs on shared or dedicated hardware.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        Shared, Dedicated, Host
      </td>

      <td>
        * \*Procurement:\*\* Optimize costs based on tenancy options.
      </td>
    </tr>

    <tr>
      <td>
        Transfer Destination (AWS Only)
      </td>

      <td>
        N/A
      </td>

      <td>
        The target destination of a data transfer operation.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        S3, EC2, CloudFront, VPC Peering
      </td>

      <td>
        * \*Networking: \*\*Analyze inter-region and inter-service data transfer costs.
      </td>
    </tr>

    <tr>
      <td>
        Transfer Source (AWS Only)
      </td>

      <td>
        N/A
      </td>

      <td>
        The origin source of a data transfer operation.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        S3, EC2, CloudFront, Direct Connect
      </td>

      <td>
        * \*Finance:\*\* Identify cost-heavy data transfer operations.
      </td>
    </tr>

    <tr>
      <td>
        Volume API Name (AWS Only)
      </td>

      <td>
        N/A
      </td>

      <td>
        Represents the API used to provision storage volumes in AWS.
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        CreateVolume, ModifyVolume, DeleteVolume
      </td>

      <td>
        * \*Engineering:\*\* Track volume provisioning activity.
      </td>
    </tr>

    <tr>
      <td>
        Volume Type (AWS Only)
      </td>

      <td>
        N/A
      </td>

      <td>
        Identifies the AWS storage volume type (EBS).
      </td>

      <td>
        Cloud Provider Specific (AWS)
      </td>

      <td>
        gp2, gp3, io1, st1, sc1
      </td>

      <td>
        * \*Engineering: \*\*Optimize storage performance and cost.
      </td>
    </tr>
  </tbody>
</Table>

# Appendix A – Charge Category Definitions

Charge Category Mapping by Cloud Provider

## Adjustment

| Cloud Provider | Charge Type                              | Description                                                                |
| -------------- | ---------------------------------------- | -------------------------------------------------------------------------- |
| AWS            | Credit                                   | Financial credit applied due to SLAs, promotions, or negotiated discounts. |
| AWS            | Refund                                   | Reimbursement for incorrect billing or overcharges.                        |
| GCP            | COMMITTED\_USAGE\_DISCOUNT               | Discount applied for committed usage agreements.                           |
| GCP            | COMMITTED\_USAGE\_DISCOUNT\_DOLLAR\_BASE | Spend-based committed use discount.                                        |
| GCP            | DISCOUNT                                 | Credits earned after reaching a contractual spending threshold.            |
| GCP            | FREE\_TIER                               | Credits applied for free-tier usage of services.                           |
| GCP            | PROMOTION                                | Promotional credits such as free trials or marketing campaign incentives.  |
| GCP            | RESELLER\_MARGIN                         | Discounts earned by resellers on every eligible line item.                 |
| GCP            | SUBSCRIPTION\_BENEFIT                    | Credits earned for long-term subscription commitments.                     |
| GCP            | SUSTAINED\_USAGE\_DISCOUNT               | Automatic discounts applied for long-term Compute Engine usage.            |
| GCP            | CREDIT\_TYPE\_UNSPECIFIED                | Unclassified credit applied to the account.                                |
| GCP            | FEE\_UTILIZATION\_OFFSET                 | Cost offsets related to specific billing mechanisms.                       |
| GCP            | SPENDING\_BASED\_DISCOUNT                | Credits provided for reaching spending milestones.                         |
| GCP            | rounding\_error                          | Adjustments applied to correct minor rounding discrepancies.               |

## Purchase

| Cloud Provider | Charge Type             | Description                                                             |
| -------------- | ----------------------- | ----------------------------------------------------------------------- |
| AWS            | Fee                     | General fees associated with AWS services.                              |
| AWS            | SavingsPlanUpfrontFee   | Upfront cost for purchasing an AWS Savings Plan.                        |
| AWS            | SavingsPlanRecurringFee | Recurring fee for maintaining an AWS Savings Plan.                      |
| AWS            | RIFee                   | Fees for purchasing Reserved Instances.                                 |
| AWS            | SupportFee              | AWS Support Plan fees.                                                  |
| Azure          | Purchase                | Charges related to Azure services and third-party marketplace products. |
| GCP            | Commitment              | Cost incurred for signing committed use contracts.                      |

## Tax

| Cloud Provider | Charge Type | Description                                                                |
| -------------- | ----------- | -------------------------------------------------------------------------- |
| AWS            | Tax         | Taxes applied to AWS services based on jurisdiction.                       |
| Azure          | Tax         | Taxes charged on Azure usage based on location and compliance regulations. |
| GCP            | Tax         | Government taxes applied on GCP services.                                  |

## Usage

| Cloud Provider | Charge Type             | Description                                                |
| -------------- | ----------------------- | ---------------------------------------------------------- |
| AWS            | Usage                   | Cost associated with regular usage of AWS services.        |
| AWS            | SavingsPlanCoveredUsage | Usage covered under an existing AWS Savings Plan.          |
| AWS            | SavingsPlanNegation     | Cost adjustments related to Savings Plan calculations.     |
| AWS            | DiscountedUsage         | Usage that has received an applied discount.               |
| AWS            | BundledDiscount         | Discounts offered for bundling services together.          |
| AWS            | PrivateRateDiscount     | Discounts applied based on private pricing agreements.     |
| AWS            | EdpDiscount             | Enterprise Discount Program reductions.                    |
| AWS            | SppDiscount             | Solution Provider Program discounts.                       |
| AWS            | DistributorDiscount     | Discounts applied to AWS resellers.                        |
| AWS            | RiVolumeDiscount        | Discounts given for purchasing Reserved Instances in bulk. |
| AWS            | UnusedReservation       | Cost for unused Reserved Instances.                        |
| AWS            | UnusedSavingsPlan       | Cost for unused Savings Plan capacity.                     |
| Azure          | Regular Usage           | Standard charges incurred based on Azure service usage.    |
| GCP            | Regular                 | Standard usage charges for GCP services.                   |

# Appendix B

| Multi Cloud Dashboard     | Platform Database      | Platform Database        | UI Labels for cloud specific dashboards | UI Labels for cloud specific dashboards | UI Labels for cloud specific dashboards | UI Labels for cloud specific dashboards | UI Labels for cloud specific dashboards |
| :------------------------ | :--------------------- | :----------------------- | :-------------------------------------- | :-------------------------------------- | :-------------------------------------- | :-------------------------------------- | :-------------------------------------- |
| Platform Vocabulary/Focus | Backend Cost Metric ID | Backend Cost Metric Name | AWS                                     | Azure                                   | Azure CSP                               | GCP                                     | OCI                                     |
| Billed Cost               | raw\_cost              | Billed Cost              | Net Unblended Cost                      | Actual Cost                             | Actual Cost                             | Cost                                    | Cost                                    |
| \--                       | raw\_unblended\_cost   | Unblended Cost           | Unblended Cost                          | N/A                                     | N/A                                     | N/A                                     | N/A                                     |
| \--                       | raw\_amortized\_cost   | Amortized Cost           | Amortized Cost                          | N/A                                     | N/A                                     | N/A                                     | N/A                                     |
| Effective Cost            | raw\_effective\_cost   | Effective Cost           | Net Amortized Cost                      | Amortized Cost                          | Effective Cost                          | Effective Cost                          | Missing (Roadmap)                       |
| List Cost                 | raw\_list\_cost        | List Cost                | List Cost                               | Retail Cost                             | Retail Cost                             | List Cost                               | N/A                                     |
| \--                       | raw\_attributed\_cost  | Attributed Cost          | N/A                                     | N/A                                     | N/A                                     | N/A                                     | Attributed Cost                         |
| Contracted Cost           | true\_cost             | True Cost                | Contracted Cost                         | Contracted Cost                         | Contracted Cost                         | Contracted Cost                         | Contracted Cost                         |

## Multi-Cloud:

* **Billed Cost:** The billed cost represents a charge serving as the basis for invoicing, inclusive of the impacts of all reduced rates and discounts while excluding the amortization of relevant purchases (one-time or recurring) paid to cover future eligible charges. This cost is denominated in the Billing Currency. The Billed Cost is commonly used to perform FinOps capabilities that require cash-basis accounting such as cost allocation, budgeting, and invoice reconciliation.
* **List Cost:** List Cost represents the cost calculated by multiplying the list unit price and the corresponding Pricing Quantity. List Cost is denominated in the Billing Currency and is commonly used for calculating savings based on various rate optimization activities, by comparing it with Billed Cost and Effective Cost.
* **Effective Cost:** Effective Cost represents a cost inclusive of the impacts of all reduced rates and discounts, augmented with the amortization of relevant purchases (one-time or recurring) paid to cover future eligible charges. The amortized portion included should be proportional to the Pricing Quantity and the time granularity of the data.
* **Contracted Cost:** Contracted Cost is denominated in the Billing Currency and is commonly used for calculating savings based on negotiation activities and Billing Plans applied in the platform, by comparing it with List Cost. THIS IS THE TRUE COST that the customer get after all mark up, discount rules and charge allocations are applied through platform BillOps module.

***Refer to standard descriptions for cloud provider specific terminology***.

## Contracted Cost Definition:

The Contracted Cost will be populated based on the default definitions provided below. If a Markup or Discount configuration is applicable, the Contracted Cost will be overridden according to the specified rules.

| Cloud/Account Type             | Contracted Cost (default) | Backend Metric ID    |
| :----------------------------- | :------------------------ | :------------------- |
| AWS                            | Unblended Cost            | raw\_unblended\_cost |
| Azure CSP                      | List Cost                 | raw\_list\_cost      |
| Azure EA                       | Actual Cost               | raw\_cost            |
| Azure Individual Subscriptions | Actual Cost               | raw\_cost            |
| GCP                            | Actual Cost               | raw\_cost            |
| OCI                            | Actual Cost               | raw\_cost            |
