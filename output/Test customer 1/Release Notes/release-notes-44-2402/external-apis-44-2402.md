---
title: External APIs 4.4 (2402)
excerpt: Released - October 2024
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
# Changelog

## What's New

* POST/cost/executive\_dashboard/spend\_by\_tagged\_untagged Get Tag And Untag Cloudwise Trend
* POST/cost/executive\_dashboard/spend\_trend\_by\_cloud Get Cost Trend By Cloud
* POST/cost/executive\_dashboard/spend\_trend\_by\_cloud\_resource\_category Get Cost Spend Trend By Product Category
* GET/v1/cost/finops\_assessment\_trigger\_history/\{cloud\_account\_id} Finops Assessment Trigger History
* GET/v1/cost/finops\_assessment\_trigger\_status/\{assessment\_run\_id} Finops Assessment Trigger Status
* GET/v1/integrations/servicenow/\{service\_account\_id}/incident/custom\_reference\_attributes List ServiceNow Incident Custom Attributes
* POST/v1/integrations/servicenow/\{service\_account\_id}/table/\{table\_name}/rows List ServiceNow Table Rows
* GET/v1/resource/inventory/item/\{corestack\_resource\_id} Get ServiceResourceInventory Details
* POST/v1/resource/inventory/lookup Lookup ServiceResourceInventory Service Accounts
* GET/v1/runbook/\{tenant\_id}/AWS/execution/filters/\{document\_type} List execution filters
* POST/v1/well-architected-framework/assessment/report/generate Schedule the generation of a report for an assessment run
* GET/v1/well-architected-framework/assessment/report/item/\{report\_id} Fetch an assessment run report by ID
* POST/v2/service\_account/summary Summarize Service Accounts
* POST/recommendations/\{tenant\_id}/account/list List Recommendations by Account
* PUT/v1/master\_accounts/item/\{master\_account\_id} Master Account Update

## What's Decommissioned

* POST~~/cost/executive\_dashboard/cost\_trend\_by\_cloud~~ Get Cost Trend By Cloud
* POST~~/cost/executive\_dashboard/tagged\_untagged\_trend\_cost\_trend~~ Get Tag And Untag Cloudwise Trend
* POST~~/cost\_anomaly/rule\_based\_cost\_anomaly~~ Get Account wise daily Rule Cost Anomaly
* GET~~/governance/account/\{tenant\_id}/\{category}/get/\{cloud\_account\_id}/governance\_configuration~~ Governance Configuration
* POST~~/v1/resource/service\_resource\_inventory~~ Get ServiceResourceInventory Details
* GET~~/v1/runbook/\{tenant\_id}/AWS/execution/filters~~ List execution filters
* POST~~/v1/well-architected-framework/assessment-run-report/create~~ Schedule the generation of a report for an assessment run
* POST~~/v1/well-architected-framework/assessment-run-report/item/\{report\_id}~~ Fetch an assessment run report by ID
* GET~~/recommendations/\{tenant\_id}/account/list~~ List Recommendations by Account

## What's Changed

* POST/budget/create Create Budget
  > 📘 Parameter
  >
  > * Change BudgetCreateUpdateRequest.budget\_details.currency (Added Enum)
* POST/budget/dashboard/budget\_alert\_exceeds\_count View Count Budget Alert Exceeds Summary
  > 📘 Parameter
  >
  > * Change BudgetSummaryRequest.filter\_params.currency (Added Enum)
* POST/budget/dashboard/budget\_summary\_count View Count Budget Summary
  > 📘 Parameter
  >
  > * Change BudgetSummaryRequest.filter\_params.currency (Added Enum)
* POST/budget/dashboard/list\_budgets View Budget Dashboard
  > 📘 Parameter
  >
  > * Change BudgetListRequest.currency (Added Enum)
* PUT/budget/update Update Budget
  > 📘 Parameter
  >
  > * Change BudgetCreateUpdateRequest.budget\_details.currency (Added Enum)
* GET/budget/\{tenant\_id}/\{budget\_id}/view List Budget Detail
  > 📘 Return Type
  >
  > * Change summary.budget\_details.currency (Added Enum)
* GET/cost/cost\_savings/cost\_saved\_recommendation List Cost Saving Recommendations
  > 📘 Parameter
  >
  > * Change currency
* PUT/cost/cost\_savings/tenants/visibility/\{tenant\_id} List Cost Saving Recommendation by Tenant
  > 📘 Parameter
  >
  > * Change ListRecommendationsTenantRequest.currency (Added Enum)
* POST/cost/costoptimizer/optimizerate/license\_benefit/hub\_discounts License Benefit Hub Discounts
  > 📘 Parameter
  >
  > * Change LicenseBenefitHubDiscountsRequest.currency (Added Enum)
* POST/cost/costoptimizer/optimizerate/license\_benefit/saving\_summary License Benefit Cost Savings Summary
  > 📘 Parameter
  >
  > * Change LicenseBenefitSavingRequest.currency (Added Enum)
* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/cloud\_accounts View Cloud Account\_ID and Cloud Account Name
  > 📘 Parameter
  >
  > * Change currency
* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/summary Tenant Wise Cost Summary
  > 📘 Parameter
  >
  > * Change currency
* POST/cost/executive\_dashboard/cloud\_forecaster\_for\_six\_months Get cloud Forecaster for six months
  > 📘 Parameter
  >
  > * Change CloudForecasterForSixMonthsRequest.currency (Added Enum)
  >
  > **Return Type**
  >
  > * Add start\_date//specify the start date. start\_date: yyyy-mm-dd
  >
  > * Add end\_date//specify the start date. start\_date: yyyy-mm-dd
  >
  > * Delete~~date~~//specify the start date. start\_date: yyyy-mm-dd
* POST/cost/executive\_dashboard/cost\_optimization\_by\_optimization\_types cost optimization by optimization type
  > 📘 Parameter
  >
  > * Change CostOptimizationByOptimizationTypesRequest.currency (Added Enum)
  >
  > **Return Type**
  >
  > * Add resource\_id//resource\_id
* POST/cost/executive\_dashboard/cost\_optimization\_trend Get cost optimization trend
  > 📘 Parameter
  >
  > * Change CostOptimizationTrendRequest.currency (Added Enum)
* GET/cost/markups\_and\_discounts/\{tenant\_id}/list List Cost Markup Rules
  > 📘 Return Type
  >
  > * Change rule\_type (Added Enum)
* PUT/cost/posture/account\_or\_tenant/visibility/cloud\_usage\_summary List Visibility Summary by Cloud Account Usage
  > 📘 Parameter
  >
  > * Change ListIdentifierWiseRequest.currency (Added Enum)
* PUT/cost/posture/account\_or\_tenant/visibility/identifier\_wise\_cost List Visibility Summary by Identifier
  > 📘 Parameter
  >
  > * Change ListIdentifierWiseRequest.currency (Added Enum)
* PUT/cost/posture/accounts List Dashboard Summary by Account
  > 📘 Parameter
  >
  > * Change CostSummaryRequest.filter.account\_type
  > * Change CostSummaryRequest.filter.cloud\_service
* POST/cost/posture/dashboard\_summary List Dashboard Summary by Account, Tenant, Service type
  > 📘 Parameter
  >
  > * Change CostDashboardSummaryRequest.currency (Added Enum)
  >
  > **Return Type**
  >
  > * Change available\_currency (Added Enum)
  >
  > * Change selected\_currency (Added Enum)
  >
  > * Change account\_usage.currency (Added Enum)
  >
  > * Change tenant\_usage.currency (Added Enum)
* PUT/cost/posture/ea\_view\_or\_csp\_view List Dashboard by Identifier
  > 📘 Parameter
  >
  > * Change CostSummaryEAOrCSPRequest.currency (Added Enum)
  > * Change CostSummaryEAOrCSPRequest.filter.account\_type
  > * Change CostSummaryEAOrCSPRequest.filter.cloud\_service
* PUT/cost/posture/ea\_view\_or\_csp\_view/visibility List Dashboard by EA or CSP View For Visibility
  > 📘 Parameter
  >
  > * Change CostSummaryEAOrCSPVisibilityRequest.currency (Added Enum)
* PUT/cost/posture/service\_type List Dashboard Summary by Cloud
  > 📘 Parameter
  >
  > * Change CostSummaryDataReqServiceType.currency (Added Enum)
* PUT/cost/posture/tenants List Dashboard Summary by Tenant
  > 📘 Parameter
  >
  > * Change CostSummaryReqModelTenant.filter.account\_type
  > * Change CostSummaryReqModelTenant.filter.cloud\_service
* GET/cost/posture/\{tenant\_id}/get\_cost\_hierarchy Get Cost Hierarchy
  > 📘 Parameter
  >
  > * Change currency
* POST/cost/ri/recommendation List Recommendations
  > 📘 Parameter
  >
  > * Change ListRIRecommendationsRequest.currency (Added Enum)
* GET/cost/ri/utilization/reservations List Cost Reservations & Utilization
  > 📘 Parameter
  >
  > * Change currency
* POST/cost\_anomaly/billing\_cost\_anomaly Get Account wise daily Billing Cost Anomaly
  > 📘 Parameter
  >
  > * Change CostAnomalySummaryRequest.currency (Added Enum)
* POST/governance/guardrails/\{tenant\_id}/policies/batch Batch Policies
  > 📘 Return Type
  >
  > * Add display\_name//Display name of the policy
  > * Add resource\_category//Category of resource
  > * Add resource\_type//Type of resource
  > * Add service\_resources//Service resources of policy
  > * Add equivalent\_policies//Equivalent policy names
  > * Change name
* POST/recommendations/\{definition\_id}/resolve\_preexecute Resolve Recommendation Action Preexecute
  > 📘 Parameter
  >
  > * Delete~~action~~//Specify the action to fetch data
* POST/recommendations/\{tenant\_id}/resolve\_preexecute/\{recommendation\_id} Resolve PreExecute Recommendation
  > 📘 Parameter
  >
  > * Delete~~action~~//Specify the action to fetch data
* POST/resource/inventory/\{tenant\_id}/resources Get Inventory Details
  > 📘 Parameter
  >
  > * Add InventoryResourceDetailsRequest.filters.fetch\_live\_status//Specify to fetch the live ping status of the AWS SSM enabled instance.
* GET/tenants List Tenant
  > 📘 Return Type
  >
  > * Change tenants.status
* PUT/tenants/\{tenant\_id} Update Tenant
  > 📘 Parameter
  >
  > * Change UpdateTenantRequest.status
* GET/users/filter-options List Users
  > 📘 Return Type
  >
  > * Change tenants.cloud\_providers.cloud\_accounts.currency (Added Enum)
  > * Change tenants.integrated\_tool\_providers.tool (Added Enum)
* POST/v1/cost/costoptimizer/optimizerate/long\_term\_savings/recommended\_reservations/savings\_summary Saving Summary for Recommended Reservations
  > 📘 Parameter
  >
  > * Change RecommendedReservationsSavingsSummaryRequest.currency (Added Enum)
* POST/v1/cost/finops\_assessment\_trigger/\{tenant\_id}/\{cloud\_account\_id} Finops Assessment Trigger
  > 📘 Return Type
  >
  > * Add assessment\_run\_id//Assessment run id
  > * Delete~~cloud\_account\_id~~//cloud account id
* POST/v1/cost/resource\_wise\_billing\_monthly/latest Returns the latest resource wise monthly bill for given service account and resource id
  > 📘 Parameter
  >
  > * Delete~~ResourceWiseBillingMonthlyLatestRequest.billing\_end\_date~~//End Date of billing period
  >
  > **Return Type**
  >
  > * Add latest\_resource\_cost//Resource cost for the usage
  >
  > * Add billing\_start\_date//Start Date of billing period
  >
  > * Delete~~rate~~//Rate for the usage
* GET/v1/feature\_requirements/list List Feature requirements
  > 📘 Return Type
  >
  > * Delete~~providers.access\_policies.cloud~~//Cloud Provider to select
  > * Change feature (Added Enum)
  > * Change providers.mandatory\_dependent\_features
  > * Change providers.optional\_dependent\_features
  > * Change providers.ondemand\_dependent\_features
* POST/v1/master\_accounts
  > 📘 Parameter
  >
  > * Add CreateMasterAccountRequest.sso\_tenant\_id//SSO tenant id
  > * Add CreateMasterAccountRequest.mfa\_enabled//Flag to enable MFA for the master account
  > * Add CreateMasterAccountRequest.custom\_tags//List of tag key/value pairs
  > * Add CreateMasterAccountRequest.third\_party\_subscription\_details//Third party subscription details
  > * Delete~~CreateMasterAccountRequest.subscription\_info.action~~//Action will be create for project master creation
  > * Delete~~CreateMasterAccountRequest.subscription\_info.subscription\_id~~//Subscription id of user
  > * Delete~~CreateMasterAccountRequest.notification\_settings.email\_template~~//Email Template
  > * Delete~~CreateMasterAccountRequest.notification\_settings.header\_logo~~//Header Logo
  > * Delete~~CreateMasterAccountRequest.notification\_settings.footer\_text~~//Footer text
  > * Delete~~CreateMasterAccountRequest.notification\_settings.template\_type~~//Type of template
  > * Delete~~CreateMasterAccountRequest.notification\_settings.email\_settings~~//Email settings
* GET/v1/master\_accounts/item/\{master\_account\_id} Master Account View
  > 📘 Return Type
  >
  > * Add notification\_settings//Notification settings
  > * Add crm\_id//CRM id
  > * Add auth\_config//Auth Configuration
  > * Delete~~segment~~//segment
  > * Delete~~industry~~//industry
  > * Delete~~country~~//country
  > * Delete~~size~~//size
  > * Delete~~region~~//region
  > * Delete~~subscription\_info.action~~//Action will be create for project master creation
  > * Delete~~subscription\_info.subscription\_id~~//Subscription id of user
* GET/v1/master\_accounts/\{master\_account\_id}/tenants Tenant List by Master Account
  > 📘 Return Type
  >
  > * Add status//Indicates the status of the Tenant
  > * Add is\_default//Is this a default tenant
* GET/v1/products/list List Products
  > 📘 Return Type
  >
  > * Change features
* POST/v1/resource/smallest\_sku\_region Get unit price of smallest sku for a specific region
  > 📘 Parameter
  >
  > * Change ResourceUnitPriceCheapestSkuRequest.currency (Added Enum)
* GET/v1/role\_templates/list List Role Templates
  > 📘 Return Type
  >
  > * Change policies.policy (Added Enum)
  > * Change integrated\_tools
* POST/v1/stacks-marketplace/products/batch Batch Stacks Marketplace Products
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
* POST/v1/stacks-marketplace/stack-definition-versions/batch Batch Stacks Marketplace Stack Definition Versions
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
* GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/publishing/\{master\_account\_id}/history Get Stacks Marketplace Stack Definitions Version Publishing History
  > 📘 Return Type
  >
  > * Add auto\_publish\_settings//Auto-Publish settings
* POST/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/publishing/\{master\_account\_id}/state Set State for Stacks Marketplace Stack Definition Version Publishing
  > 📘 Parameter
  >
  > * Add StacksMarketplaceStackPublishingState.auto\_publish\_settings//Auto-Publish settings
  >
  > **Return Type**
  >
  > * Add auto\_publish\_settings//Auto-Publish settings
* GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/publishing/\{master\_account\_id}/state Get State for Stacks Marketplace Stack Definition Version Publishing
  > 📘 Return Type
  >
  > * Add auto\_publish\_settings//Auto-Publish settings
* POST/v1/stacks-marketplace/stack-definitions/batch Batch Stacks Marketplace Stack Definitions
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
* GET/v1/stacks-marketplace/stack-definitions/item/\{stack\_definition\_id}/history Get Stacks Marketplace Stack Definition History
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
* POST/v1/stacks-marketplace/stack-deployment/batch Batch Stacks Marketplace Stack Deployments
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
* POST/v1/stacks-marketplace/stack-deployment/history/batch Batch Stacks Marketplace Stack Deployment History
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
  > * Delete~~deployment\_id~~//Deployment ID
  > * Delete~~stack\_version\_id~~//Stack version ID
  > * Delete~~stack\_deployment\_action~~//Deployment action of the resource
  > * Delete~~job\_id~~//Job ID
  > * Delete~~initiated\_at~~//Initiated at
  > * Delete~~completed\_at~~//Completed at
  > * Delete~~status~~//Deployment execution status
  > * Delete~~initiated\_by~~//Initiated by
  > * Delete~~distributor\_id~~//Distributor ID
  > * Delete~~input\_parameters~~//JSON encoded string of input parameters
  > * Delete~~run\_name~~//Run name
  > * Delete~~status\_message~~//Status message
* GET/v1/user/switch\_account/\{master\_account\_id} Switch Master Account
  > 📘 Return Type
  >
  > * Add user\_guide\_url//User Guide URL
  > * Add support\_url//Support URL
  > * Add terms\_and\_conditions\_url//Terms and Conditions URL
* GET/v1/user\_details Get User session and roles details
  > 📘 Return Type
  >
  > * Add user\_guide\_url//User Guide URL
  > * Add support\_url//Support URL
  > * Add terms\_and\_conditions\_url//Terms and Conditions URL
* POST/v1/workload-query/resource/batch Returns a list of ServiceResourceInventory
  > 📘 Return Type
  >
  > * Add service\_resource\_id//Unique identifier of the resource
* POST/v2/audit/auditlog/list Audit List
  > 📘 Parameter
  >
  > * Change AuditLogListRequest.filters.event\_types
  > * Change AuditLogListRequest.filters.event\_actions
* POST/v2/schedule\_recommendations/filters Schedule Recommendations Filters
  > 📘 Return Type
  >
  > * Change currencies
* POST/v2/schedule\_recommendations/list\_resource\_schedule Schedule Recommendations Resource Schedule List
  > 📘 Return Type
  >
  > * Change currency (Added Enum)
* POST/v2/schedule\_recommendations/list\_schedules Schedule Recommendations Schedule List
  > 📘 Parameter
  >
  > * Change ScheduleRecommendationScheduleRequest.currencies
* POST/v2/schedule\_recommendations/resource\_details Schedule Recommendations Resource Details
  > 📘 Return Type
  >
  > * Change currency (Added Enum)
* POST/v2/schedule\_recommendations/summary Schedule Recommendations Summary
  > 📘 Parameter
  >
  > * Change ScheduleRecommendationSummaryRequest.currency (Added Enum)
* POST/v2/service\_account/create Create a new Service Account
  > 📘 Parameter
  >
  > * Add ServiceAccountDetails.billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  > * Change ServiceAccountDetails.currency (Added Enum)
  > * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
* POST/v2/service\_account/item/\{service\_account\_id} Update Service Account details
  > 📘 Parameter
  >
  > * Add ServiceAccountDetails.billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change ServiceAccountDetails.currency (Added Enum)
  >
  > * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
  >
  > **Return Type**
  >
  > * Add billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change currency (Added Enum)
  >
  > * Change onboarded\_features.feature (Added Enum)
* GET/v2/service\_account/item/\{service\_account\_id} Get Service Account details
  > 📘 Return Type
  >
  > * Add billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  > * Change currency (Added Enum)
  > * Change onboarded\_features.feature (Added Enum)
* GET/v2/service\_account/item/\{service\_account\_id}/credentials\_validation Validate Service Account Credentials
  > 📘 Return Type
  >
  > * Add billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  > * Change currency (Added Enum)
  > * Change onboarded\_features.feature (Added Enum)
* POST/v2/service\_account/item/\{service\_account\_id}/dry\_run Validate update of Service Account details
  > 📘 Parameter
  >
  > * Add ServiceAccountDetails.billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change ServiceAccountDetails.currency (Added Enum)
  >
  > * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
  >
  > **Return Type**
  >
  > * Add billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change currency (Added Enum)
  >
  > * Change onboarded\_features.feature (Added Enum)
* POST/v2/service\_account/item/\{service\_account\_id}/extended\_dry\_run Validate update of Service Account details and check if the Governance Configuration can be accepted by the Cloud/Tool provider
  > 📘 Parameter
  >
  > * Add ServiceAccountDetails.billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change ServiceAccountDetails.currency (Added Enum)
  >
  > * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
  >
  > **Return Type**
  >
  > * Add billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change currency (Added Enum)
  >
  > * Change onboarded\_features.feature (Added Enum)
* POST/v2/service\_account/item/\{service\_account\_id}/sync\_status Trigger refresh of Sync Status
  > 📘 Parameter
  >
  > * Add ServiceAccountSync.finops\*\*savings\_plans//Savings Plans current status
  >
  > **Return Type**
  >
  > * Add finops\*\*savings\_plans//Savings Plans current status
* GET/v2/service\_account/item/\{service\_account\_id}/sync\_status Get Current Sync Status
  > 📘 Return Type
  >
  > * Add finops\_\_savings\_plans//Savings Plans current status
* GET/v2/service\_account/item/\{service\_account\_id}/sync\_status\_history Get Sync Status History
  > 📘 Return Type
  >
  > * Add finops\_\_savings\_plans//Savings Plans status history
* POST/v2/service\_account/list List Service Accounts
  > 📘 Parameter
  >
  > * Add ServiceAccountListRequest.filters.include\_billing\_as\_parent//Also include billing accounts as parents.
  > * Add ServiceAccountListRequest.filters.sync\_status.finops\_\_savings\_plans//Savings Plans current status
  > * Change ServiceAccountListRequest.filters.currencies
  > * Change ServiceAccountListRequest.filters.onboarded\_any
  > * Change ServiceAccountListRequest.filters.onboarded\_all

## What’s Coming in Next Release (2403)

### What's New

* POST/cost/executive\_dashboard/spend\_by\_tagged\_untagged Get Tag And Untag Cloudwise Trend
* POST/cost/executive\_dashboard/spend\_trend\_by\_cloud Get Cost Trend By Cloud
* POST/cost/executive\_dashboard/spend\_trend\_by\_cloud\_resource\_category Get Cost Spend Trend By Product Category
* GET/v1/cost/finops\_assessment\_trigger\_history/\{cloud\_account\_id} Finops Assessment Trigger History
* GET/v1/cost/finops\_assessment\_trigger\_status/\{assessment\_run\_id} Finops Assessment Trigger Status
* GET/v1/integrations/servicenow/\{service\_account\_id}/incident/custom\_reference\_attributes List ServiceNow Incident Custom Attributes
* POST/v1/integrations/servicenow/\{service\_account\_id}/table/\{table\_name}/rows List ServiceNow Table Rows
* GET/v1/policy/configuration/policy/\{policy\_id}/tenant/\{tenant\_id}/service\_account\_list List accounts for policy configuration
* GET/v1/policy/configuration/\{policy\_id}/service\_account/\{service\_account\_id} Get Policy parameter configuration Account
* POST/v1/policy/configuration/\{policy\_id}/service\_account/\{service\_account\_id} Update Policy parameter configuration Account
* DELETE/v1/policy/configuration/\{policy\_id}/service\_account/\{service\_account\_id} Delete Policy parameter configuration Account
* POST/v1/policy/configuration/\{policy\_id}/service\_account\_batch Get account policy configuration batch
* GET/v1/policy/configuration/\{policy\_id}/tenant/\{tenant\_id} Get Policy parameter configuration tenant
* POST/v1/policy/configuration/\{policy\_id}/tenant/\{tenant\_id} Update Policy parameter configuration Tenant
* DELETE/v1/policy/configuration/\{policy\_id}/tenant/\{tenant\_id} Delete Policy parameter configuration Tenant
* GET/v1/resource/inventory/item/\{corestack\_resource\_id} Get ServiceResourceInventory Details
* POST/v1/resource/inventory/lookup Lookup ServiceResourceInventory Service Accounts
* POST/v1/resource/tags/bulk\_remediation Create Bulk Resource Tag Remediation
* POST/v1/resource/tags/bulk\_remediation\_status Return bulk Resource Tag Remediation Status
* POST/v1/resource/tags/remediation/\{tenant\_id} Create Resource Tag Remediation
* POST/v1/resource/virtual\_machine\_agents/batch Batch VM Agents Details
* POST/v1/resource/virtual\_machine\_agents/list List VM Agents Details
* GET/v1/runbook/\{tenant\_id}/AWS/execution/filters/\{document\_type} List execution filters
* POST/v1/schedules/batch Fetch a batch of schedules
* POST/v1/schedules/create Creates a Schedule
* GET/v1/schedules/item/\{schedule\_id} Retrieve Schedule
* POST/v1/schedules/item/\{schedule\_id} Updates a Schedule
* DELETE/v1/schedules/item/\{schedule\_id} Delete Schedule
* POST/v1/schedules/list List Schedules of given category
* POST/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/cost-estimate Initiates the cost estimation of a deployment run that could happen on a service account
* GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/cost-estimate/\{background\_job\_id}/status Gets the cost estimation of a deployment run that could happen on a service account
* POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/resource/batch Returns a batch of TagPostureResources
* POST/v1/well-architected-framework/assessment/report/generate Schedule the generation of a report for an assessment run
* GET/v1/well-architected-framework/assessment/report/item/\{report\_id} Fetch an assessment run report by ID
* POST/v2/service\_account/summary Summarize Service Accounts
* POST/recommendations/\{tenant\_id}/account/list List Recommendations by Account
* PUT/v1/master\_accounts/item/\{master\_account\_id} Master Account Update

### What's Decommissioned

* POST~~/cost/executive\_dashboard/cost\_trend\_by\_cloud~~ Get Cost Trend By Cloud
* POST~~/cost/executive\_dashboard/tagged\_untagged\_trend\_cost\_trend~~ Get Tag And Untag Cloudwise Trend
* POST~~/cost\_anomaly/rule\_based\_cost\_anomaly~~ Get Account wise daily Rule Cost Anomaly
* GET~~/governance/account/\{tenant\_id}/validate\_summary~~ Cloud Accounts Summary
* GET~~/governance/account/\{tenant\_id}/\{category}/get/\{cloud\_account\_id}/governance\_configuration~~ Governance Configuration
* POST~~/resource/tags/\{tenant\_id}/remediation Create Resource~~ Tag Remediation
* POST~~/resource/tags/\{tenant\_id}/remediation\_status/\{cloud}~~ Get Resource Tag Remediation Status
* POST~~/v1/resource/service\_resource\_inventory~~ Get ServiceResourceInventory Details
* GET~~/v1/runbook/\{tenant\_id}/AWS/execution/filters~~ List execution filters
* POST~~/v1/well-architected-framework/assessment-run-report/create~~ Schedule the generation of a report for an assessment run
* POST~~/v1/well-architected-framework/assessment-run-report/item/\{report\_id}~~ Fetch an assessment run report by ID
* POST~~/v1/well-architected-framework/\{tenant\_id}/policy-params/get~~ Get execution parameters for policy mapped to WAF framework
* POST~~/v1/well-architected-framework/\{tenant\_id}/policy-params/set~~ Configure execution parameters for policy mapped to WAF framework
* GET~~/recommendations/\{tenant\_id}/account/list~~ List Recommendations by Account

### What's Changed

* POST/budget/create Create Budget
  > 📘 Parameter
  >
  > * Change BudgetCreateUpdateRequest.budget\_details.currency (Added Enum)
* POST/budget/dashboard/budget\_alert\_exceeds\_count View Count Budget Alert Exceeds Summary
  > 📘 Parameter
  >
  > * Change BudgetSummaryRequest.filter\_params.currency (Added Enum)
* POST/budget/dashboard/budget\_summary\_count View Count Budget Summary
  > 📘 Parameter
  >
  > * Change BudgetSummaryRequest.filter\_params.currency (Added Enum)
* POST/budget/dashboard/list\_budgets View Budget Dashboard
  > 📘 Parameter
  >
  > * Change BudgetListRequest.currency (Added Enum)
* PUT/budget/update Update Budget
  > 📘 Parameter
  >
  > * Change BudgetCreateUpdateRequest.budget\_details.currency (Added Enum)
* GET/budget/\{tenant\_id}/\{budget\_id}/view List Budget Detail
  > 📘 Return Type
  >
  > * Change summary.budget\_details.currency (Added Enum)
* GET/cost/cost\_savings/cost\_saved\_recommendation List Cost Saving Recommendations
  > 📘 Parameter
  >
  > * Change currency
* PUT/cost/cost\_savings/tenants/visibility/\{tenant\_id} List Cost Saving Recommendation by Tenant
  > 📘 Parameter
  >
  > * Change ListRecommendationsTenantRequest.currency (Added Enum)
* POST/cost/costoptimizer/optimizerate/license\_benefit/hub\_discounts License Benefit Hub Discounts
  > 📘 Parameter
  >
  > * Change LicenseBenefitHubDiscountsRequest.currency (Added Enum)
* POST/cost/costoptimizer/optimizerate/license\_benefit/saving\_summary License Benefit Cost Savings Summary
  > 📘 Parameter
  >
  > * Change LicenseBenefitSavingRequest.currency (Added Enum)
* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/cloud\_accounts View Cloud Account\_ID and Cloud Account Name
  > 📘 Parameter
  >
  > * Change currency
* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/summary Tenant Wise Cost Summary
  > 📘 Parameter
  >
  > * Change currency
* POST/cost/executive\_dashboard/cloud\_forecaster\_for\_six\_months Get cloud Forecaster for six months
  > 📘 Parameter
  >
  > * Change CloudForecasterForSixMonthsRequest.currency (Added Enum)
  >
  > **Return Type**
  >
  > * Add start\_date//specify the start date. start\_date: yyyy-mm-dd
  >
  > * Add end\_date//specify the start date. start\_date: yyyy-mm-dd
  >
  > * Delete~~date~~//specify the start date. start\_date: yyyy-mm-dd
* POST/cost/executive\_dashboard/cost\_optimization\_by\_optimization\_types cost optimization by optimization type
  > 📘 Parameter
  >
  > * Change CostOptimizationByOptimizationTypesRequest.currency (Added Enum)
  >
  > **Return Type**
  >
  > * Add resource\_id//resource\_id
* POST/cost/executive\_dashboard/cost\_optimization\_trend Get cost optimization trend
  > 📘 Parameter
  >
  > * Change CostOptimizationTrendRequest.currency (Added Enum)
* GET/cost/markups\_and\_discounts/\{tenant\_id}/list List Cost Markup Rules
  > 📘 Return Type
  >
  > * Change rule\_type (Added Enum)
* PUT/cost/posture/account\_or\_tenant/visibility/cloud\_usage\_summary List Visibility Summary by Cloud Account Usage
  > 📘 Parameter
  >
  > * Change ListIdentifierWiseRequest.currency (Added Enum)
* PUT/cost/posture/account\_or\_tenant/visibility/identifier\_wise\_cost List Visibility Summary by Identifier
  > 📘 Parameter
  >
  > * Change ListIdentifierWiseRequest.currency (Added Enum)
* PUT/cost/posture/accounts List Dashboard Summary by Account
  > 📘 Parameter
  >
  > * Change CostSummaryRequest.filter.account\_type
  > * Change CostSummaryRequest.filter.cloud\_service
* POST/cost/posture/dashboard\_summary List Dashboard Summary by Account, Tenant, Service type
  > 📘 Parameter
  >
  > * Change CostDashboardSummaryRequest.currency (Added Enum)
  >
  > **Return Type**
  >
  > * Change available\_currency (Added Enum)
  >
  > * Change selected\_currency (Added Enum)
  >
  > * Change account\_usage.currency (Added Enum)
  >
  > * Change tenant\_usage.currency (Added Enum)
* PUT/cost/posture/ea\_view\_or\_csp\_view List Dashboard by Identifier
  > 📘 Parameter
  >
  > * Change CostSummaryEAOrCSPRequest.currency (Added Enum)
  > * Change CostSummaryEAOrCSPRequest.filter.account\_type
  > * Change CostSummaryEAOrCSPRequest.filter.cloud\_service
* PUT/cost/posture/ea\_view\_or\_csp\_view/visibility List Dashboard by EA or CSP View For Visibility
  > 📘 Parameter
  >
  > * Change CostSummaryEAOrCSPVisibilityRequest.currency (Added Enum)
* PUT/cost/posture/service\_type List Dashboard Summary by Cloud
  > 📘 Parameter
  >
  > * Change CostSummaryDataReqServiceType.currency (Added Enum)
* PUT/cost/posture/tenants List Dashboard Summary by Tenant
  > 📘 Parameter
  >
  > * Change CostSummaryReqModelTenant.filter.account\_type
  > * Change CostSummaryReqModelTenant.filter.cloud\_service
* GET/cost/posture/\{tenant\_id}/get\_cost\_hierarchy Get Cost Hierarchy
  > 📘 Parameter
  >
  > * Change currency
* POST/cost/ri/recommendation List Recommendations
  > 📘 Parameter
  >
  > * Change ListRIRecommendationsRequest.currency (Added Enum)
* GET/cost/ri/utilization/reservations List Cost Reservations & Utilization
  > 📘 Parameter
  >
  > * Change currency
* POST/cost\_anomaly/billing\_cost\_anomaly Get Account wise daily Billing Cost Anomaly
  > 📘 Parameter
  >
  > * Change CostAnomalySummaryRequest.currency (Added Enum)
* POST/governance/guardrails/\{tenant\_id}/policies/batch Batch Policies
  > 📘 Return Type
  >
  > * Add display\_name//Display name of the policy
  > * Add resource\_category//Category of resource
  > * Add resource\_type//Type of resource
  > * Add service\_resources//Service resources of policy
  > * Add equivalent\_policies//Equivalent policy names
  > * Change name
* POST/operation/automation/scripts/\{tenant\_id} Create Script
  > 📘 Parameter
  >
  > * Change CreateScriptRequest.platform
* GET/operation/automation/scripts/\{tenant\_id} List Scripts
  > 📘 Return Type
  >
  > * Change scripts.platform
* POST/operation/automation/scripts/\{tenant\_id}/execute Execute Script
  > 📘 Parameter
  >
  > * Add ExecuteScriptRequest.job\_details//Execution input such as script/host details
  > * Delete~~ExecuteScriptRequest.host\_details~~//Execution input such as script/host details
* PUT/operation/automation/\{tenant\_id}/scripts/\{script\_id} Update Script
  > 📘 Parameter
  >
  > * Change CreateScriptRequest.platform
* GET/operation/automation/\{tenant\_id}/scripts/\{script\_id} Describe Script
  > 📘 Return Type
  >
  > * Change platform
* POST/recommendations/\{definition\_id}/resolve\_preexecute Resolve Recommendation Action Preexecute
  > 📘 Parameter
  >
  > * Delete~~action~~//Specify the action to fetch data
* POST/recommendations/\{tenant\_id}/resolve\_preexecute/\{recommendation\_id} Resolve PreExecute Recommendation
  > 📘 Parameter
  >
  > * Delete~~action~~//Specify the action to fetch data
* POST/resource/inventory/\{tenant\_id}/resources Get Inventory Details
  > 📘 Parameter
  >
  > * Add InventoryResourceDetailsRequest.filters.fetch\_live\_status//Specify to fetch the live ping status of the AWS SSM enabled instance.
* GET/tenants List Tenant
  > 📘 Return Type
  >
  > * Change tenants.status
* PUT/tenants/\{tenant\_id} Update Tenant
  > 📘 Parameter
  >
  > * Change UpdateTenantRequest.status
* GET/users/filter-options List Users
  > 📘 Return Type
  >
  > * Change tenants.cloud\_providers.cloud\_accounts.currency (Added Enum)
  > * Change tenants.integrated\_tool\_providers.tool (Added Enum)
* POST/v1/cost/costoptimizer/optimizerate/long\_term\_savings/recommended\_reservations/savings\_summary Saving Summary for Recommended Reservations
  > 📘 Parameter
  >
  > * Change RecommendedReservationsSavingsSummaryRequest.currency (Added Enum)
* POST/v1/cost/finops\_assessment\_trigger/\{tenant\_id}/\{cloud\_account\_id} Finops Assessment Trigger
  > 📘 Return Type
  >
  > * Add assessment\_run\_id//Assessment run id
  > * Delete~~cloud\_account\_id~~//cloud account id
* POST/v1/cost/resource\_wise\_billing\_monthly/latest Returns the latest resource wise monthly bill for given service account and resource id
  > 📘 Parameter
  >
  > * Delete~~ResourceWiseBillingMonthlyLatestRequest.billing\_end\_date~~//End Date of billing period
  >
  > **Return Type**
  >
  > * Add latest\_resource\_cost//Resource cost for the usage
  >
  > * Add billing\_start\_date//Start Date of billing period
  >
  > * Delete~~rate~~//Rate for the usage
* GET/v1/feature\_requirements/list List Feature requirements
  > 📘 Return Type
  >
  > * Delete~~providers.access\_policies.cloud~~//Cloud Provider to select
  > * Change feature (Added Enum)
  > * Change providers.mandatory\_dependent\_features
  > * Change providers.optional\_dependent\_features
  > * Change providers.ondemand\_dependent\_features
* POST/v1/master\_accounts
  > 📘 Parameter
  >
  > * Add CreateMasterAccountRequest.sso\_tenant\_id//SSO tenant id
  > * Add CreateMasterAccountRequest.mfa\_enabled//Flag to enable MFA for the master account
  > * Add CreateMasterAccountRequest.custom\_tags//List of tag key/value pairs
  > * Add CreateMasterAccountRequest.third\_party\_subscription\_details//Third party subscription details
  > * Delete~~CreateMasterAccountRequest.subscription\_info.action~~//Action will be create for project master creation
  > * Delete~~CreateMasterAccountRequest.subscription\_info.subscription\_id~~//Subscription id of user
  > * Delete~~CreateMasterAccountRequest.notification\_settings.email\_template~~//Email Template
  > * Delete~~CreateMasterAccountRequest.notification\_settings.header\_logo~~//Header Logo
  > * Delete~~CreateMasterAccountRequest.notification\_settings.footer\_text~~//Footer text
  > * Delete~~CreateMasterAccountRequest.notification\_settings.template\_type~~//Type of template
  > * Delete~~CreateMasterAccountRequest.notification\_settings.email\_settings~~//Email settings
* GET/v1/master\_accounts/item/\{master\_account\_id} Master Account View
  > 📘 Return Type
  >
  > * Add notification\_settings//Notification settings
  > * Add crm\_id//CRM id
  > * Add auth\_config//Auth Configuration
  > * Delete~~segment~~//segment
  > * Delete~~industry~~//industry
  > * Delete~~country~~//country
  > * Delete~~size~~//size
  > * Delete~~region~~//region
  > * Delete~~subscription\_info.action~~//Action will be create for project master creation
  > * Delete~~subscription\_info.subscription\_id~~//Subscription id of user
* GET/v1/master\_accounts/\{master\_account\_id}/tenants Tenant List by Master Account
  > 📘 Return Type
  >
  > * Add status//Indicates the status of the Tenant
  > * Add is\_default//Is this a default tenant
* GET/v1/products/list List Products
  > 📘 Return Type
  >
  > * Change features
* POST/v1/resource/smallest\_sku\_region Get unit price of smallest sku for a specific region
  > 📘 Parameter
  >
  > * Change ResourceUnitPriceCheapestSkuRequest.currency (Added Enum)
* GET/v1/role\_templates/list List Role Templates
  > 📘 Return Type
  >
  > * Change policies.policy (Added Enum)
  > * Change integrated\_tools
* POST/v1/stacks-marketplace/products/batch Batch Stacks Marketplace Products
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
* POST/v1/stacks-marketplace/stack-definition-versions/batch Batch Stacks Marketplace Stack Definition Versions
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
* GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/publishing/\{master\_account\_id}/history Get Stacks Marketplace Stack Definitions Version Publishing History
  > 📘 Return Type
  >
  > * Add auto\_publish\_settings//Auto-Publish settings
* POST/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/publishing/\{master\_account\_id}/state Set State for Stacks Marketplace Stack Definition Version Publishing
  > 📘 Parameter
  >
  > * Add StacksMarketplaceStackPublishingState.auto\_publish\_settings//Auto-Publish settings
  >
  > **Return Type**
  >
  > * Add auto\_publish\_settings//Auto-Publish settings
* GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/publishing/\{master\_account\_id}/state Get State for Stacks Marketplace Stack Definition Version Publishing
  > 📘 Return Type
  >
  > * Add auto\_publish\_settings//Auto-Publish settings
* POST/v1/stacks-marketplace/stack-definitions/batch Batch Stacks Marketplace Stack Definitions
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
* GET/v1/stacks-marketplace/stack-definitions/item/\{stack\_definition\_id}/history Get Stacks Marketplace Stack Definition History
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
* POST/v1/stacks-marketplace/stack-deployment/batch Batch Stacks Marketplace Stack Deployments
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
* POST/v1/stacks-marketplace/stack-deployment/history/batch Batch Stacks Marketplace Stack Deployment History
  > 📘 Return Type
  >
  > * Add results//Map from identifier to response model
  > * Delete~~deployment\_id~~//Deployment ID
  > * Delete~~stack\_version\_id~~//Stack version ID
  > * Delete~~stack\_deployment\_action~~//Deployment action of the resource
  > * Delete~~job\_id~~//Job ID
  > * Delete~~initiated\_at~~//Initiated at
  > * Delete~~completed\_at~~//Completed at
  > * Delete~~status~~//Deployment execution status
  > * Delete~~initiated\_by~~//Initiated by
  > * Delete~~distributor\_id~~//Distributor ID
  > * Delete~~input\_parameters~~//JSON encoded string of input parameters
  > * Delete~~run\_name~~//Run name
  > * Delete~~status\_message~~//Status message
* POST/v1/stacks-marketplace/stack-deployment/item/\{stack\_deployment\_id}/execute Execute Stacks Marketplace Stack Deployment
  > 📘 Parameter
  >
  > * Add StackMarketplaceStackDeploymentExecute.estimated\_cost//Estimated cost of the stack before deployment.
  >
  > **Return Type**
  >
  > * Add estimated\_cost//Estimated cost of the stack before deployment.
* GET/v1/user/switch\_account/\{master\_account\_id} Switch Master Account
  > 📘 Return Type
  >
  > * Add user\_guide\_url//User Guide URL
  > * Add support\_url//Support URL
  > * Add terms\_and\_conditions\_url//Terms and Conditions URL
  > * Add user.products//Products enabled in the master account
  > * Delete~~alias~~//Alias details.
  > * Delete~~workflow~~//Workflow details
  > * Delete~~is\_full\_access~~//Whether full access or not.
  > * Delete~~dashboard\_reference~~//Dashboard reference.
  > * Delete~~payment~~//Payment list.
  > * Delete~~user.product\_bundle\_name~~//Project Bundle Name of the users.
  > * Change user.crm\_id
  > * Change audit (Data Type)
* GET/v1/user\_details Get User session and roles details
  > 📘 Return Type
  >
  > * Add user\_guide\_url//User Guide URL
  > * Add support\_url//Support URL
  > * Add terms\_and\_conditions\_url//Terms and Conditions URL
  > * Add user.products//Products enabled in the master account
  > * Delete~~alias~~//Alias details.
  > * Delete~~workflow~~//Workflow details
  > * Delete~~is\_full\_access~~//Whether full access or not.
  > * Delete~~dashboard\_reference~~//Dashboard reference.
  > * Delete~~payment~~//Payment list.
  > * Delete~~user.product\_bundle\_name~~//Project Bundle Name of the users.
  > * Change user.crm\_id
  > * Change audit (Data Type)
* POST/v1/well-architected-framework/assessment-run-question/batch Get a batch of Assessment Run History Question details
  > 📘 Return Type
  >
  > * Add sync\_failure\_reason//Sync failure reason
  > * Add answers.sync\_failure\_reason//Sync failure reason
* POST/v1/well-architected-framework/assessment-run/batch Get a batch of assessment run details
  > 📘 Return Type
  >
  > * Add sync\_failure\_reason//Sync failure reason
* POST/v1/well-architected-framework/assessment-run/create Start an assessment run for the assessment definition
  > 📘 Return Type
  >
  > * Add sync\_failure\_reason//Sync failure reason
* GET/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id} Fetch the details for an assessment run by ID
  > 📘 Return Type
  >
  > * Add sync\_failure\_reason//Sync failure reason
* POST/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id}/answer Answer a question or best practice
  > 📘 Parameter
  >
  > * Add WellArchitectedFrameworkAssessmentRunAnswerRequest.answer.sync\_failure\_reason//Sync failure reason
  >
  > **Return Type**
  >
  > * Add sync\_failure\_reason//Sync failure reason
  >
  > * Add answers.sync\_failure\_reason//Sync failure reason
* POST/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id}/set-state Set the state for an assessment run
  > 📘 Return Type
  >
  > * Add sync\_failure\_reason//Sync failure reason
* POST/v1/workload-query/resource/batch Returns a list of ServiceResourceInventory
  > 📘 Return Type
  >
  > * Add service\_resource\_id//Unique identifier of the resource
* POST/v2/audit/auditlog/list Audit List
  > 📘 Parameter
  >
  > * Change AuditLogListRequest.filters.event\_types
  > * Change AuditLogListRequest.filters.event\_actions
* POST/v2/schedule\_recommendations/filters Schedule Recommendations Filters
  > 📘 Return Type
  >
  > * Change currencies
* POST/v2/schedule\_recommendations/list\_resource\_schedule Schedule Recommendations Resource Schedule List
  > 📘 Return Type
  >
  > * Change currency (Added Enum)
* POST/v2/schedule\_recommendations/list\_schedules Schedule Recommendations Schedule List
  > 📘 Parameter
  >
  > * Change ScheduleRecommendationScheduleRequest.currencies
* POST/v2/schedule\_recommendations/resource\_details Schedule Recommendations Resource Details
  > 📘 Return Type
  >
  > * Change currency (Added Enum)
* POST/v2/schedule\_recommendations/summary Schedule Recommendations Summary
  > 📘 Parameter
  >
  > * Change ScheduleRecommendationSummaryRequest.currency (Added Enum)
* POST/v2/service\_account/create Create a new Service Account
  > 📘 Parameter
  >
  > * Add ServiceAccountDetails.billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  > * Change ServiceAccountDetails.currency (Added Enum)
  > * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
* POST/v2/service\_account/item/\{service\_account\_id} Update Service Account details
  > 📘 Parameter
  >
  > * Add ServiceAccountDetails.billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change ServiceAccountDetails.currency (Added Enum)
  >
  > * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
  >
  > **Return Type**
  >
  > * Add billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change currency (Added Enum)
  >
  > * Change onboarded\_features.feature (Added Enum)
* GET/v2/service\_account/item/\{service\_account\_id} Get Service Account details
  > 📘 Return Type
  >
  > * Add billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  > * Change currency (Added Enum)
  > * Change onboarded\_features.feature (Added Enum)
* GET/v2/service\_account/item/\{service\_account\_id}/credentials\_validation Validate Service Account Credentials
  > 📘 Return Type
  >
  > * Add billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  > * Change currency (Added Enum)
  > * Change onboarded\_features.feature (Added Enum)
* POST/v2/service\_account/item/\{service\_account\_id}/dry\_run Validate update of Service Account details
  > 📘 Parameter
  >
  > * Add ServiceAccountDetails.billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change ServiceAccountDetails.currency (Added Enum)
  >
  > * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
  >
  > **Return Type**
  >
  > * Add billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change currency (Added Enum)
  >
  > * Change onboarded\_features.feature (Added Enum)
* POST/v2/service\_account/item/\{service\_account\_id}/extended\_dry\_run Validate update of Service Account details and check if the Governance Configuration can be accepted by the Cloud/Tool provider
  > 📘 Parameter
  >
  > * Add ServiceAccountDetails.billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change ServiceAccountDetails.currency (Added Enum)
  >
  > * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
  >
  > **Return Type**
  >
  > * Add billing\_account\_id//Link to Service Account that is used to retrieve billing information.
  >
  > * Change currency (Added Enum)
  >
  > * Change onboarded\_features.feature (Added Enum)
* POST/v2/service\_account/item/\{service\_account\_id}/sync\_status Trigger refresh of Sync Status
  > 📘 Parameter
  >
  > * Add ServiceAccountSync.finops\*\*savings\_plans//Savings Plans current status
  >
  > **Return Type**
  >
  > * Add finops\*\*savings\_plans//Savings Plans current status
* GET/v2/service\_account/item/\{service\_account\_id}/sync\_status Get Current Sync Status
  > 📘 Return Type
  >
  > * Add finops\*\*savings\_plans//Savings Plans current status
* GET/v2/service\_account/item/\{service\_account\_id}/sync\_status\_history Get Sync Status History
  > 📘 Return Type
  >
  > * Add finops\*\*savings\_plans//Savings Plans status history
* POST/v2/service\_account/list List Service Accounts
  > 📘 Parameter
  >
  > * Add ServiceAccountListRequest.filters.include\_billing\_as\_parent//Also include billing accounts as parents.
  > * Add ServiceAccountListRequest.filters.only\_restricted\_cloud//Only include accounts in restricted datacenters
  > * Add ServiceAccountListRequest.filters.exclude\_restricted\_cloud//Exclude all accounts in restricted datacenters
  > * Add ServiceAccountListRequest.filters.sync\_status.finops\_\_savings\_plans//Savings Plans current status
  > * Change ServiceAccountListRequest.filters.currencies
  > * Change ServiceAccountListRequest.filters.onboarded\_any
  > * Change ServiceAccountListRequest.filters.onboarded\_all
