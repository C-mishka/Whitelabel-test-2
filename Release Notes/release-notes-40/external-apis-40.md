---
title: External APIs 4.0 (2301)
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
# Changelog

## What's New

* POST/compliance/executive\_dashboard/compliance Compliance Control Health by Control Categories
* POST/compliance/executive\_dashboard/control\_health Compliance Control Health by Control Categories
* POST/compliance/executive\_dashboard/risk Compliance Risks By Cloud Accounts
* POST/compliance/\{tenant\_id}/compliance\_control\_mapping/get\_assessment\_job\_details List compliance control mapping, get\_assessment\_job\_details
* POST/security/executive\_dashboard/threats/by\_resource\_category Get Threat by Resource Category
* POST/security/executive\_dashboard/violations/by\_cloud\_account Get Config Violation by Cloud Account
* POST/security/executive\_dashboard/violations/by\_region Get Config Violation By Region
* POST/security/executive\_dashboard/violations/by\_resource\_category Get Config Violation by Resource Category
* POST/security/executive\_dashboard/violations/trend\_by\_severity Get Config Violation trend by severity
* GET/self\_service/\{tenant\_id}/catalog/\{cloud\_account\_id} Create Service Catalog
* DELETE/self\_service/\{tenant\_id}/catalog/\{cloud\_account\_id} Delete Service Catalog
* PUT/users/profile/active-tenant Update active tenant for a user
* POST/v1/background\_job/batch Returns a batch of BackgroundJobs
* POST/v1/background\_job/list Returns a list of BackgroundJobs ids
* POST/v1/background\_job/log Returns a batch of log entries for BackgroundJob
* GET/v1/background\_job/stats Returns a list of BackgroundJobs ids
* POST/v1/cost/costoptimizer/optimizerate/long\_term\_savings/recommended\_reservations/savings\_summary Saving Summary for Recommended Reservations
* POST/v1/executive\_dashboard/batch Get Dashboard Definitions
* GET/v1/executive\_dashboard/item/\{dashboard\_id} Get Dashboard Definition
* DELETE/v1/executive\_dashboard/item/\{dashboard\_id} Delete Dashboard Definition
* GET/v1/executive\_dashboard/item/\{dashboard\_id}/acl Get Dashboard Definition ACL
* PUT/v1/executive\_dashboard/item/\{dashboard\_id}/acl Update Dashboard Definition ACL
* DELETE/v1/executive\_dashboard/item/\{dashboard\_id}/acl Delete Dashboard Definition
* GET/v1/executive\_dashboard/item/\{dashboard\_id}/acl\_context Evaluate Dashboard Definition ACL context
* GET/v1/executive\_dashboard/item/\{dashboard\_id}/acl\_eval Evaluate Dashboard Definition ACL
* GET/v1/executive\_dashboard/item/\{dashboard\_id}/history Get the history of a Dashboard Definition
* POST/v1/executive\_dashboard\_version/batch Get Dashboard Versions
* GET/v1/executive\_dashboard\_version/item/\{version\_id} Get Dashboard Definition Version
* GET/v1/executive\_dashboard\_version/item/\{version\_id}/make-head Make Dashboard Definition Version the Head version
* GET/v1/executive\_dashboard\_version/item/\{version\_id}/make-release Make Dashboard Definition Version the Release version
* POST/v1/tag\_baseline/batch Get Dashboard Versions
* GET/v1/tag\_baseline/item/\{baseline\_id} Get Tag Baseline Definition
* DELETE/v1/tag\_baseline/item/\{baseline\_id} Delete Tag Baseline Definition
* GET/v1/tag\_baseline/item/\{baseline\_id}/history Get the history of a Tag Baseline Definition
* GET/v1/tag\_baseline/item/\{baseline\_id}/set-state Set state of Tag Baseline Definition
* POST/v1/tag\_baseline\_version/batch Get Dashboard Versions
* GET/v1/tag\_baseline\_version/item/\{version\_id} Get Tag Baseline Definition Version
* GET/v1/tag\_baseline\_version/item/\{version\_id}/make-head Make Tag Baseline Definition Version the Head version
* GET/v1/tag\_baseline\_version/item/\{version\_id}/make-release Make Tag Baseline Definition Version the Release version
* POST/v2/security/executive\_dashboard/access/by\_cloud\_account Get Access Violation by Cloud Account
* POST/v2/security/executive\_dashboard/access/by\_region Get Access Violation By Region
* POST/v2/security/executive\_dashboard/access/trend\_by\_severity Get Access Violation trend by severity

## What's Deprecated

* POST~~/compliance/\{tenant\_id}/compliance\_control\_mapping/get\_assessment\_job\_details'~~ List compliance control mapping, get\_assessment\_job\_details
* GET~~/self\_service/\{tenant\_id}/catalog/\{cloud\_id}~~ Create Service Catalog
* PUT~~/self\_service/\{tenant\_id}/catalog/\{cloud\_id}~~ Delete Service Catalog
* GET~~/v1/executive\_dashboard/item/\{id}~~ Get Dashboard Definition
* DELETE~~/v1/executive\_dashboard/item/\{id}~~ Delete Dashboard Definition
* GET~~/v1/executive\_dashboard/item/\{id}/acl~~ Get Dashboard Definition ACL
* PUT~~/v1/executive\_dashboard/item/\{id}/acl~~ Update Dashboard Definition ACL
* DELETE~~/v1/executive\_dashboard/item/\{id}/acl~~ Delete Dashboard Definition
* GET~~/v1/executive\_dashboard/item/\{id}/acl\_context~~ Evaluate Dashboard Definition ACL context
* GET~~/v1/executive\_dashboard/item/\{id}/acl\_eval~~ Evaluate Dashboard Definition ACL
* GET~~/v1/executive\_dashboard/item/\{id}/history~~ Get the history of a Dashboard Definition
* GET~~/v1/executive\_dashboard\_version/item/\{id}~~ Get Dashboard Definition Version
* GET~~/v1/executive\_dashboard\_version/item/\{id}/make-head~~ Make Dashboard Definition Version the Head version
* GET~~/v1/executive\_dashboard\_version/item/\{id}/make-release~~ Make Dashboard Definition Version the Release version
* GET~~/v1/tag\_baseline/item/\{id}~~ Get Tag Baseline Definition
* DELETE~~/v1/tag\_baseline/item/\{id}~~ Delete Tag Baseline Definition
* GET~~/v1/tag\_baseline/item/\{id}/history~~ Get the history of a Tag Baseline Definition
* GET~~/v1/tag\_baseline/item/\{id}/set-state~~ Set state of Tag Baseline Definition
* GET~~/v1/tag\_baseline\_version/item/\{id}~~ Get Tag Baseline Definition Version
* GET~~/v1/tag\_baseline\_version/item/\{id}/make-head~~ Make Tag Baseline Definition Version the Head version
* GET~~/v1/tag\_baseline\_version/item/\{id}/make-release~~ Make Tag Baseline Definition Version the Release version

## What's Changed

* POST/budget/create Create Budget

> 📘 Parameter
>
> Change BudgetCreateUpdateReqModel.budget\_details.currency (Added Enum)

* POST/budget/dashboard/budget\_alert\_exceeds\_count View Count Budget Alert Exceeds Summary

> 📘 Parameter
>
> Change BudgetSummaryReqModel.filter\_params.currency (Added Enum)

* POST/budget/dashboard/budget\_summary\_count View Count Budget Summary

> 📘 Parameter
>
> Change BudgetSummaryReqModel.filter\_params.currency (Added Enum)

* POST/budget/dashboard/list\_budgets View Budget Dashboard

> 📘 Parameter
>
> Change BudgetListReqModel.currency (Added Enum)

* PUT/budget/update Update Budget

> 📘 Parameter
>
> Change BudgetCreateUpdateReqModel.budget\_details.currency (Added Enum)

* GET/budget/\{budget\_id}/view List Budget Detail

> 📘 Return Type
>
> Change summary.budget\_details.currency (Added Enum)

* POST/compliance/\{tenant\_id}/control\_mapping/on\_demand\_execute\_control Compliance On Demand Control\_execute

> 📘 Parameter
>
> Change ComplianceControlReqModel.cloud\_accounts

* POST/compliance/\{tenant\_id}/control\_mapping/on\_demand\_execute\_standard Compliance On Demand Standard\_execute

> 📘 Parameter
>
> Change ComplianceStandardReqModel.cloud\_accounts

* PUT/cost/cost\_savings/accounts List Cost Savings Account Summary

> 📘 Parameter
>
> Change BillingAccountSummaryRequest.currency (Added Enum)

* PUT/cost/cost\_savings/accounts/visibility/\{tenant\_id} List Cost Saving Recommendation

> 📘 Parameter
>
> * Add ListRecommendationsRequestModel.classification//Classifications based on OSCAR pillars. Accepted values: Operation, Security, Cost, Access, Resource
> * Delete~~ListRecommendationsRequestModel.classifications~~//Classifications based on OSCAR pillars. Accepted values: Operation, Security, Cost, Access, Resource
> * Delete~~ListRecommendationsRequestModel.currency~~//currency of the cost. Example 'currency':'USD'
> * Change ListRecommendationsRequestModel.sub\_classification

* GET/cost/cost\_savings/cost\_saved\_recommendation List Cost Saving Recommendations

> 📘 Parameter
>
> Change currency

* PUT/cost/cost\_savings/tenants List Cost Savings Tenant Summary

> 📘 Parameter
>
> Change BillingAccountSummaryRequest.currency (Added Enum)

* PUT/cost/cost\_savings/tenants/visibility/\{tenant\_id} List Cost Saving Recommendation by Tenant

> 📘 Parameter
>
> * Change ListRecommendationsTenantRequestModel.sub\_classification
> * Change ListRecommendationsTenantRequestModel.currency (Added Enum)

* POST/cost/costoptimizer/optimizerate/license\_benefit/hub\_discounts License Benefit Hub Discounts

> 📘 Parameter
>
> Change LicenseBenefitHubDiscountsRequest.currency (Added Enum)

* POST/cost/costoptimizer/optimizerate/license\_benefit/saving\_summary License Benefit Cost Savings Summary

> 📘 Parameter
>
> * Add LicenseBenefitSavingRequest.tenant\_id//Specify the tenant ID. This is a unique ID and can be retrieved using the List Tenants API.
> * Change LicenseBenefitSavingRequest.currency (Added Enum)

* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/cloud\_accounts View Cloud Account\_ID and Cloud Account Name

> 📘 Parameter
>
> * currency change into required
> * service\_name change into required
> * Change currency
> * Change service\_name

* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/summary Tenant Wise Cost Summary

> 📘 Parameter
>
> * currency change into required
> * Change currency

* POST/cost/costoptimizer/optimizeusage/\{tenant\_id}/view\_recommendations Resource Wise Recommendation(Savings) Data

> 📘 Parameter
>
> * Add CostOptimizationReqViewRecommendation
> * Delete~~CostoptimizationReqViewRecommendation~~

* PUT/cost/discounts/\{tenant\_id}/create Create Cost Discount Rule

> 📘 Parameter
>
> * Add CreateMarkupsRequest
> * Delete~~UpdateMarkupsRequest~~

* PUT/cost/discounts/\{tenant\_id}/update Update Cost Discount Rule

> 📘 Parameter
>
> * Add UpdateMarkupsRequest.service//Cloud Provider to select
> * Change UpdateMarkupsRequest.end\_date
> * Change UpdateMarkupsRequest.rule\_name
> * Change UpdateMarkupsRequest.is\_active
> * Change UpdateMarkupsRequest.rule\_scope
> * Change UpdateMarkupsRequest.discount\_percentage
> * Change UpdateMarkupsRequest.start\_date

* POST/cost/executive\_dashboard/budget\_drift Get Actual or Forecast Budget Drift

> 📘 Parameter
>
> Change BudgetDriftRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/cloud\_forecaster\_for\_six\_months Get cloud Forecaster for six months

> 📘 Parameter
>
> Change CloudForecasterForSixMonthsRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/cost\_anomalies\_by\_cloud Get Cost Spend By Cloud and Resource Category

> 📘 Parameter
>
> Change CostAnomalyByCloudRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/cost\_optimization\_by\_optimization\_types cost optimization by optimization type

> 📘 Parameter
>
> Change CostOptimizationByOptimizationTypesRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/cost\_optimization\_trend Get cost optimization trend

> 📘 Parameter
>
> Change CostOptimizationTrendRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/cost\_trend\_by\_cloud Get Cost Trend By Cloud

> 📘 Parameter
>
> Change CostTrendByCloudRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/geo\_coordinates\_for\_regions geo cordinates for regions

> 📘 Return Type
>
> Add normalized\_region

* POST/cost/executive\_dashboard/spend-by-billing-type Get Cost Spend By Billing Type

> 📘 Parameter
>
> Change CostSpendByBillingTypeRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/spend-by-cloud Get Cost Spend By Cloud

> 📘 Parameter
>
> Change CostSpendByCloudRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/spend-by-cloud-account Get Cost Spend By Cloud Account

> 📘 Parameter
>
> Change CostSpendByCloudAccountRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/spend\_by\_cloud\_resource\_category Get Cost Spend By Cloud and Resource Category

> 📘 Parameter
>
> Change CostSpendByCloudResourceCategoryRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/spend\_by\_cloud\_tenant Get Cost Spend By Cloud and Tenant

> 📘 Parameter
>
> Change CostSpendByCloudTenantRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/spend\_by\_region Get Cost Spend By Region

> 📘 Parameter
>
> Change CostSpendByRegionRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/tagged\_and\_untagged\_resources Get Tagged and Untagged Resources Cost By Product Category

> 📘 Parameter
>
> Change TaggedUntaggedResourcesByProductCategoryRequest.currency (Added Enum)

* POST/cost/executive\_dashboard/tagged\_and\_untagged\_spend\_by\_cloud Get Tagged and Untagged Spend Cloud Wise

> 📘 Parameter
>
> Change TaggedAndUntaggedResourceByCloudRequestModel.currency (Added Enum)

* POST/cost/executive\_dashboard/tagged\_untagged\_trend\_cost\_trend Get Tag And Untag Cloudwise Trend

> 📘 Parameter
>
> Change TaggedAndUntaggedCostTrendRequestModel.currency (Added Enum)

* POST/cost/executive\_dashboard/top\_budgets Get Top Budget By Tenant

> 📘 Parameter
>
> Change TopBudgetByTenantRequest.currency (Added Enum)

* PUT/cost/markups/\{tenant\_id}/create Create Cost Markup Rule

> 📘 Parameter
>
> * Add CreateMarkupsRequest
> * Delete~~UpdateMarkupsRequest~~

* PUT/cost/markups/\{tenant\_id}/update Update Cost Markup Rule

> 📘 Parameter
>
> * Add UpdateMarkupsRequest.service//Cloud Provider to select
> * Change UpdateMarkupsRequest.end\_date
> * Change UpdateMarkupsRequest.rule\_name
> * Change UpdateMarkupsRequest.is\_active
> * Change UpdateMarkupsRequest.rule\_scope
> * Change UpdateMarkupsRequest.discount\_percentage
> * Change UpdateMarkupsRequest.start\_date

* PUT/cost/posture/account\_or\_tenant/visibility/cloud\_usage\_summary List Visibility Summary by Cloud Account Usage

> 📘 Parameter
>
> Change ListIdentifierWiseRequest.currency (Added Enum)

* PUT/cost/posture/account\_or\_tenant/visibility/identifier\_wise\_cost List Visibility Summary by Identifier

> 📘 Parameter
>
> Change ListIdentifierWiseRequest.currency (Added Enum)

* POST/cost/posture/dashboard\_summary List Dashboard Summary by Account, Tenant, Service type

> 📘 Parameter
>
> * Change CostDashboardSummaryRequest.currency (Added Enum)\
>   Return Type
> * Change available\_currency (Added Enum)
> * Change selected\_currency (Added Enum)
> * Change account\_usage.currency (Added Enum)
> * Change tenant\_usage.currency (Added Enum)

* PUT/cost/posture/ea\_view\_or\_csp\_view List Dashboard by Identifier

> 📘 Parameter
>
> Change CostSummaryEAOrCSPReqModel.currency (Added Enum)

* PUT/cost/posture/ea\_view\_or\_csp\_view/visibility List Dashboard by EA or CSP View For Visibility

> 📘 Parameter
>
> Change CostSummaryEAOrCSPVisibilityReqModel.currency (Added Enum)

* PUT/cost/posture/service\_type List Dashboard Summary by Cloud

> 📘 Parameter
>
> Change CostSummaryDataReqServiceType.currency (Added Enum)

* GET/cost/posture/\{tenant\_id}/get\_cost\_hierarchy Get Cost Hierarchy

> 📘 Parameter
>
> Change currency

* POST/cost/ri/recommendation List Recommendations

> 📘 Parameter
>
> Change ListRIRecommendationsRequest.currency (Added Enum)

* GET/cost/ri/utilization/reservations List Cost Reservations & Utilization

> 📘 Parameter
>
> * currency change into required
> * Change currency

* PUT/cost/ri\_markups/\{tenant\_id}/create Create Cost RI-Markup Rule

> 📘 Parameter
>
> * Add CreateMarkupsRequest
> * Delete~~UpdateMarkupsRequest~~

* PUT/cost/ri\_markups/\{tenant\_id}/update Update Cost RI-Markup Rule

> 📘 Parameter
>
> * Add UpdateMarkupsRequest.service//Cloud Provider to select
> * Change UpdateMarkupsRequest.end\_date
> * Change UpdateMarkupsRequest.rule\_name
> * Change UpdateMarkupsRequest.is\_active
> * Change UpdateMarkupsRequest.rule\_scope
> * Change UpdateMarkupsRequest.discount\_percentage
> * Change UpdateMarkupsRequest.start\_date

* GET/cost/schedule\_recommendation/dashboard/summary List Schedule Recommendation Account Dashboard Summary

> 📘 Parameter
>
> Change currency

* GET/cost/schedule\_recommendation/resource/summary List Schedule Recommendation Resource Dashboard Summary

> 📘 Parameter
>
> Change currency

* POST/cost\_anomaly/billing\_cost\_anomaly Get Account wise daily Billing Cost Anomaly

> 📘 Parameter
>
> * Change CostAnomalySummaryRequest.currency (Added Enum)
> * Change CostAnomalySummaryRequest.start\_date
> * Change CostAnomalySummaryRequest.end\_date

* POST/cost\_anomaly/rule\_based\_cost\_anomaly Get Account wise daily Rule Cost Anomaly

> 📘 Parameter
>
> * Change CostAnomalySummaryRequest.currency (Added Enum)
> * Change CostAnomalySummaryRequest.start\_date
> * Change CostAnomalySummaryRequest.end\_date

* POST/governance/account/settings/access/post/\{tenant\_id} Assessment Validation

> 📘 Parameter
>
> Change AssessmentValidationRequest.category

* POST/governance/account/\{tenant\_id}/create/cloud\_accounts On-board Cloud Accounts

> 📘 Parameter
>
> * Change CloudAccountCreateRequestModel.currency (Added Enum)
> * Change CloudAccountCreateRequestModel.metadata
> * Change CloudAccountCreateRequestModel.auth\_values

* POST/governance/account/\{tenant\_id}/create/validate\&summary Validate Cloud Account Auth Credentials

> 📘 Parameter
>
> Change ValidationRequestDataModel.auth\_values

* POST/governance/account/\{tenant\_id}/create/\{cloud\_account\_id}/assessment\_validation\_result Assessment Validation Details

> 📘 Parameter
>
> Change AssessmentValidationRequestDataModel.category (Added Enum)

* POST/governance/account/\{tenant\_id}/create/\{cloud\_account\_id}/revalidate\_assessment Assessment Re-Validation

> 📘 Parameter
>
> Change AssessmentValidationRequestDataModel.category (Added Enum)

* GET/governance/account/\{tenant\_id}/get/validate\&summary Cloud Accounts Summary

> 📘 Return Type
>
> Change cloudwise\_summary

* GET/governance/account/\{tenant\_id}/get/\{cloud\_account\_id}/list\_child\_accounts List Child Accounts

> 📘 Return Type
>
> Change child\_accounts

* PUT/governance/account/\{tenant\_id}/update/\{cloud\_account\_id} Update Cloud Account

> 📘 Parameter
>
> * Change CloudAccountUpdateRequestModel.currency (Added Enum)
> * Change CloudAccountUpdateRequestModel.preferred\_regions
> * Change CloudAccountUpdateRequestModel.auth\_values

* PUT/governance/account/\{tenant\_id}/update/\{parent\_account\_id}/onboard\_csp\_subscription On-Boarding CSP Subscription

> 📘 Parameter
>
> Change CSPOnboardSubscriptionRequestModel.auth\_values

* GET/governance/guardrails/policies/\{tenant\_id}/list List Policy Schedules

> 📘 Return Type
>
> * Change schedules.id
> * Change schedules.name

* POST/operation/automation/scripts/\{tenant\_id}/execute Execute Script

> 📘 Parameter
>
> * Delete~~ExecuteScriptRequest.config\_type~~//Config type of the script(s)
> * Change ExecuteScriptRequest.host\_details.playbook\_hosts

* POST/operation/automation/templates/\{tenant\_id} Create Template

> 📘 Parameter
>
> * Add CreateTemplateReq.blueprint\_support//Flag to add template to blueprints
> * Delete~~CreateTemplateReq.blueprint\_enabled~~//Flag to add template to blueprints

* GET/operation/automation/\{tenant\_id}/scripts/\{script\_id} Describe Script

> 📘 Return Type
>
> Change updated\_at

* PUT/operation/automation/\{tenant\_id}/templates/\{template\_id} Update Template

> 📘 Parameter
>
> * Add CreateTemplateReq.blueprint\_support//Flag to add template to blueprints
> * Delete~~CreateTemplateReq.blueprint\_enabled~~//Flag to add template to blueprints

* POST/operations/automation/blueprints/\{tenant\_id}/create Create Blueprints

> 📘 Parameter
>
> * Add CreateBlueprintRequest
> * Delete~~CreateblueprintRequest~~

* PUT/operations/automation/blueprints/\{tenant\_id}/update/\{blueprint\_id} Update Blueprints

> 📘 Parameter
>
> * Add CreateBlueprintRequest
> * Delete~~CreateblueprintRequest~~

* GET/operations/automation/\{tenant\_id}/list List Template and Script Schedules

> 📘 Return Type
>
> * Change schedules.id
> * Change schedules.name

* PUT/operations/monitoring\_and\_alerts/monitoring\_templates/\{tenant\_id}/edit\_template Update Operations Alert Configuration Template

> 📘 Parameter
>
> Change EditTemplateRequest.configuration\_data

* POST/resource/business\_applications/applications/\{tenant\_id}/create Create Application in Business Application

> 📘 Parameter
>
> Change CreateApplicationsRequest.cloud\_account\_details

* PUT/resource/business\_applications/applications/\{tenant\_id}/update/\{application\_id} Update Application in Business Application

> 📘 Parameter
>
> Change CreateApplicationsRequest.cloud\_account\_details

* POST/resource/inventory/\{tenant\_id}/count Get Inventory Count

> 📘 Parameter
>
> * Add CategoryCountRequest.filters.default\_value//Default value \[by default: false] If default = true, displays count only for that particular default\_resource/default\_category If default = false, displays count for all the category/resource except that mentioned in default\_resource/default\_category.
> * Delete~~CategoryCountRequest.filters.default~~//Default value
> * Change CategoryCountRequest.filters.category
> * Change CategoryCountRequest.filters.default\_resource
> * Change CategoryCountRequest.filters.default\_category

* GET/resource/inventory/\{tenant\_id}/rediscover Inventory Trigger Re-discovery

> 📘 Return Type
>
> * Change data.service\_account\_name
> * Change data.created\_by
> * Change data.service\_account\_id
> * Change data.service\_id
> * Change data.service\_type
> * Change data.message
> * Change data.tenant\_id

* POST/resource/inventory/\{tenant\_id}/resources Get Inventory Details

> 📘 Parameter
>
> * Change InventoryResourceDetailsRequest.filters.category
> * Change InventoryResourceDetailsRequest.filters.component
> * Change InventoryResourceDetailsRequest.filters.resource
> * Change InventoryResourceDetailsRequest.filters.operation\_id

* POST/resource/tags/\{tenant\_id}/remediation\_status/\{cloud} Get Resource Tag Remediation Status

> 📘 Parameter
>
> * Change GetRemediationStatusRequestModel.resource\_category
> * Change GetRemediationStatusRequestModel.resource\_type
> * Change GetRemediationStatusRequestModel.resource
> * Change GetRemediationStatusRequestModel.resource\_filter
> * Change GetRemediationStatusRequestModel.resource\_id

* GET/resource/\{tenant\_id}/locks/\{cloud}/get\_filters List Resource Lock Config Rule Filters

> 📘 Parameter
>
> * Add zone//to list zone of cloud account
> * Change resources
> * Change region
> * Change applicability\_by
> * Change tags
> * Change resource\_group
> * Change is\_tag\_wise

> 📘 Return Type
>
> * Add scope//ID of resource filter
> * Add applicability\_by//List applicability filters of cloud account
> * Add tag\_keys//Get tags keys of cloud account
> * Add regions//List of regions of cloud account
> * Add resources//Get resource filters of cloud account
> * Add resource\_groups//List of resource groups of cloud account
> * Add zone//List zone of cloud account
> * Delete~~status~~//Status of the Lock filters
> * Delete~~message~~//Message of the Lock filters
> * Delete~~data~~//scope of Lock filters

* POST/resources/business\_applications/application\_group/create/\{tenant\_id} Create Application Group in Business Application

> 📘 Parameter
>
> Change CreateApplicationGroupRequest.cloud\_account\_details

* PUT/resources/business\_applications/application\_group/\{tenant\_id}/update/\{application\_group\_id} Update Application Group in Business Application

> 📘 Parameter
>
> Change CreateApplicationGroupRequest.cloud\_account\_details

* POST/resources/business\_applications/cost\_center/create/\{tenant\_id} Create Cost Center in Business Application

> 📘 Parameter
>
> Change CreateCostCenterRequest.cloud\_account\_details

* PUT/resources/business\_applications/cost\_center/\{tenant\_id}/update/\{cost\_center\_id} Update Cost Center in Business Application

> 📘 Parameter
>
> Change CreateCostCenterRequest.cloud\_account\_details

* POST/resources/business\_applications/environment/create/\{tenant\_id} Create Environment in Business Application

> 📘 Parameter
>
> Change CreateEnvironmentRequest.cloud\_account\_details

* PUT/resources/business\_applications/environment/\{tenant\_id}/update/\{environment\_id} Update Environment in Business Application

> 📘 Parameter
>
> Change CreateEnvironmentRequest.cloud\_account\_details

* POST/resources/business\_applications/tag\_pattern/create/\{tenant\_id} Create Tag Pattern in Business Application

> 📘 Parameter
>
> Change CreateTagPatternsRequest.cloud\_account\_details

* GET/resources/business\_applications/tag\_pattern/list/\{tenant\_id}/ List Tag Pattern in Business Application

> 📘 Return Type
>
> * Delete~~tagpatterns.tagpattern\_id~~//Unique ID of the Tag pattern.
> * Delete~~tagpatterns.name~~//Name of the tag pattern.
> * Delete~~tagpatterns.scope~~//Scope of the tag pattern [Cloud Account,Tenant]
> * Delete~~tagpatterns.match\_type~~//Match type of the tag pattern [StringMatch, Regex]
> * Delete~~tagpatterns.tag\_key~~//Tag key associated with the tag pattern.
> * Delete~~tagpatterns.tag\_value\_mapper~~//Tag value mapper of the tag pattern [Environment,Application,ApplicationGroup,CostCenter]
> * Delete~~tagpatterns.created\_at~~//Created date of the tag pattern in UTC\
>   Deletetagpatterns.updated\_at//Latest updated date of the tag pattern in UTC
> * Delete~~tagpatterns.auto\_create~~//Is it auto create or not

* PUT/resources/business\_applications/tag\_pattern/\{tenant\_id}/update/\{tagpattern\_id} Update Tag Pattern in Business Application

> 📘 Parameter
>
> Change CreateTagPatternsRequest.cloud\_account\_details

* POST/security/executive\_dashboard/threats/by\_cloud\_accounts Get Threat by Cloud Accounts

> 📘 Parameter
>
> * Add SecurityDashboardRequest
> * Delete~~SecurityDashboardByTrendRequest~~

> 📘 Return Type
>
> * Delete~~summary\_by\_accounts.count\_by\_severity.high~~//Threats High Total Count
> * Delete~~summary\_by\_accounts.count\_by\_severity.medium~~//Threats Medium Total Count
> * Delete~~summary\_by\_accounts.count\_by\_severity.low~~//Threats Low Total Count

* POST/security/executive\_dashboard/threats/by\_region Get Threat by Region

> 📘 Parameter
>
> * Add SecurityDashboardRequest
> * Delete~~SecurityDashboardByTrendRequest~~

> 📘 Return Type
>
> * Delete~~summary\_by\_cloudprovider.cloud\_provider~~//Visibility for the Cloud Provider
> * Delete~~summary\_by\_cloudprovider.count\_by\_regions~~//Threats Count by region

* POST/security/executive\_dashboard/threats/trend\_by\_severity Get Threats by Trend

> 📘 Parameter
>
> * Add SecurityDashboardRequest
> * Delete~~SecurityDashboardByTrendRequest~~

> 📘 Return Type
>
> * Delete~~summary\_by\_month.count\_by\_severity.high~~//Threats High Total Count
> * Delete~~summary\_by\_month.count\_by\_severity.medium~~//Threats Medium Total Count
> * Delete~~summary\_by\_month.count\_by\_severity.low~~//Threats Low Total Count

* POST/security/executive\_dashboard/vulnerabilities/by\_cloud\_account Get Vulnerability by Cloud Account

> 📘 Parameter
>
> * Add SecurityDashboardRequest
> * Delete~~SecurityDashboardByTrendRequest~~

> 📘 Return Type
>
> * Change summary\_by\_accounts.count\_by\_severity.critical
> * Change summary\_by\_accounts.count\_by\_severity.high
> * Change summary\_by\_accounts.count\_by\_severity.medium
> * Change summary\_by\_accounts.count\_by\_severity.low
> * Change summary\_by\_accounts.count\_by\_severity.none

* POST/security/executive\_dashboard/vulnerabilities/by\_region Get Vulnerability by Region

> 📘 Parameter
>
> * Add SecurityDashboardRequest
> * Delete~~SecurityDashboardByTrendRequest~~

* POST/security/executive\_dashboard/vulnerabilities/trend\_by\_severity Get Vulnerability by Trend

> 📘 Parameter
>
> * Add SecurityDashboardRequest
> * Delete~~SecurityDashboardByTrendRequest~~

> 📘 Return Type
>
> * Change summary\_by\_month.count\_by\_severity.critical
> * Change summary\_by\_month.count\_by\_severity.high
> * Change summary\_by\_month.count\_by\_severity.medium
> * Change summary\_by\_month.count\_by\_severity.low
> * Change summary\_by\_month.count\_by\_severity.none

* POST/self\_service/resource\_catalogs/\{tenant\_id}/create Create Resource Catalog

> 📘 Parameter
>
> * Add ResourceCatalogServiceLevelDataModel
> * Delete~~ResourceCatalogservicelevelDataModel~~

* PUT/self\_service/resource\_catalogs/\{tenant\_id}/\{catalog\_id} Update Resource Catalog

> 📘 Parameter
>
> * Add ResourceCatalogServiceLevelDataModel
> * Delete~~ResourceCatalogservicelevelDataModel~~

* POST/usergroups/create Create Usergroup

> 📘 Parameter
>
> * Add UserGroupCreateRequest.tenant\_ids//List of tenant IDs within the corestack account
> * Delete~~UserGroupCreateRequest.tenant\_id~~//ID of the tenant within the Test Customer 1 account
> * Change UserGroupCreateRequest.roles
> * Change UserGroupCreateRequest.users
> * Change UserGroupCreateRequest.scope

* GET/users/filter-options List Users

> 📘 Return Type
>
> Change tenants.cloud\_providers.cloud\_accounts.currency (Added Enum)

* GET/users/list List Users

> 📘 Return Type
>
> * Delete~~users.user\_id~~//ID of the User. This is an auto generated and unique in the Test Customer 1 system
> * Delete~~users.username~~//Username is unique in the Test Customer 1 system. User can use this to login to Test Customer 1 portal in addition to email
> * Delete~~users.status~~//Current Status of the user - active or inactive. Inactive user cannot login or use AccessKeys
> * Delete~~users.email~~//Email of the User. This is unique in the Test Customer 1 system
> * Delete~~users.role\_assignment~~//List of roles assignments or the user. The same user can be assigned different roles in different tenants
> * Delete~~users.timezone\_id~~//Id of the Timezone such as Asia/Kolkata, Asia/Dubai and so on

* GET/users/view/\{user\_id} Describe User

> 📘 Return Type
>
> * Delete~~role\_assignment.tenant\_name~~//Name of the tenant within the Test Customer 1 account
> * Delete~~role\_assignment.tenant\_id~~//ID of the tenant within the Test Customer 1 account
> * Delete~~role\_assignment.roles~~//List of roles for this tenant. User can have multiple roles within a tenant

* POST/users/\{user\_id}/activate\_user/\{auth\_token} Activate User

> 📘 Return Type
>
> * Add user\_id//User ID
> * Delete~~first\_name~~//first name
> * Delete~~last\_name~~//last name
> * Delete~~mobile~~//mobile

* POST/v1/executive\_dashboard\_version/create Create new Dashboard Definition Version

> 📘 Parameter
>
> Add DashboardDefinitionVersion.details.description

> 📘 Return Type
>
> Add details.description

* POST/v1/executive\_dashboard\_version/parseImport Parse Dashboard Definition Version

> 📘 Return Type
>
> Add description

* POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/cloud\_account/list Returns a list of TagPostureCloudAccountSummary identifiers based on input filters

> 📘 Parameter
>
> * Add TagPostureSummaryListRequest.filters.resource\_categories//Resource categories to filter (all if missing)
> * Add TagPostureSummaryListRequest.filters.resource\_components//Resource components to filter (all if missing)
> * Add TagPostureSummaryListRequest.filters.resource\_types//Resources types to filter (all if missing)
> * Add TagPostureSummaryListRequest.filters.supports\_remediation\_only//Whether to only return resources that support remediation
> * Change TagPostureSummaryListRequest.sort.column (Added Enum)

* POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/resource/list Returns a list of TagPostureResourceSummary identifiers based on input filters

> 📘 Parameter
>
> * Add TagPostureSummaryListRequest.filters.resource\_categories//Resource categories to filter (all if missing)
> * Add TagPostureSummaryListRequest.filters.resource\_components//Resource components to filter (all if missing)
> * Add TagPostureSummaryListRequest.filters.resource\_types//Resources types to filter (all if missing)
> * Add TagPostureSummaryListRequest.filters.supports\_remediation\_only//Whether to only return resources that support remediation
> * Change TagPostureSummaryListRequest.sort.column (Added Enum)

* PUT/\{tenant\_id}/budgets/threshold\_alerts/update Update Budget Threshold Alerts

> 📘 Parameter
>
> * Add ThresholdAlertUpdateReqModel.threshold\_details.id//Threshold alert id which can be retrieved from View Budget Threshold Alerts API
> * Delete~~ThresholdAlertUpdateReqModel.threshold\_details.\_id~~//Threshold alert id

* POST/\{tenant\_id}/budgets/threshold\_alerts/view View Budget Threshold Alerts

> 📘 Return Type
>
> Add threshold\_details.id//threshold id
