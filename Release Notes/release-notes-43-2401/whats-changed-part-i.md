---
title: External APIs 4.3 (2401) - What's Changed Part-I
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
# What's Changed

* GET/access/posture/governance\_summary/list Get Access Summary Count

> 📘 Parameter
>
> * Change services

* GET/access/posture/governance\_summary\_dashboard Get Access Summary Dashboard Count

> 📘 Parameter
>
> * Change services

> 📘 Return Type
>
> * Change service\_name

* GET/access/posture/view\_violations Get Access Violations

> 📘 Parameter
>
> * Change services

* POST/access/visibility/details Get Access Detail

> 📘 Parameter
>
> * Change services

* GET/access/visibility/filter Get Access Visibility Filter

> 📘 Parameter
>
> * Change services

* POST/budget/create Create Budget

> 📘 Parameter
>
> * Add BudgetCreateUpdateRequest
>
> * Delete~~BudgetCreateUpdateReqModel~~

> 📘 Return Type
>
> * Delete~~message~~//budget create/update success message

* POST/budget/dashboard/budget\_alert\_exceeds\_count View Count Budget Alert Exceeds Summary

> 📘 Parameter
>
> * Add BudgetSummaryRequest
> * Delete~~BudgetSummaryReqModel~~

* POST/budget/dashboard/budget\_summary\_count View Count Budget Summary

> 📘 Parameter
>
> * Add BudgetSummaryRequest
> * Delete~~BudgetSummaryReqModel~~

* POST/budget/dashboard/list\_budgets View Budget Dashboard

> 📘 Parameter
>
> * Add BudgetListRequest
>
> * Delete~~BudgetListReqModel~~

> 📘 Return Type
>
> * Change budgets\_list.budget\_scope\_details.clouds

* POST/budget/filter\_values View Create Budget Advanced Filters

> 📘 Parameter
>
> * Add BudgetListConstraintsRequest
> * Delete~~BudgetListConstraintsReqModel~~

* PUT/budget/update Update Budget

> 📘 Parameter
>
> * Add BudgetCreateUpdateRequest
>
> * Delete~~BudgetCreateUpdateReqModel~~

> 📘 Return Type
>
> * Delete~~message~~//budget create/update success message

* DELETE/budget/\{tenant\_id}/\{budget\_id}/delete Delete Budget

> 📘 Return Type
>
> * Delete~~message~~//Response message.

* GET/budget/\{tenant\_id}/\{budget\_id}/view List Budget Detail

> 📘 Return Type
>
> * Delete~~summary.budget\_details.filters.environment~~//environment with id name
> * Delete~~summary.budget\_details.filters.application~~//application with id name
> * Delete~~summary.budget\_details.filters.application\_group~~//application\_group with id name
> * Delete~~summary.budget\_details.filters.cost\_center~~//cost\_center with id name

* GET/compliance/compliance\_control\_mapping/assessment\_summary\_by\_job Get compliance assessment summary by assessment job number

> 📘 Return Type
>
> * Delete~~categorized\_count.violations~~//Number of policies which are in violation status.
> * Delete~~categorized\_count.success~~//Number of policies which are in success status.
> * Delete~~categorized\_count.error~~//Number of policies which are in error status.
> * Delete~~categorized\_count.in\_progress~~//Number of policies which are in in\_progress status.
> * Delete~~categorized\_count.none~~//Number of policies which are not having any status or in none status

* POST/compliance/executive\_dashboard/compliance Compliance Security Dashboard Summary

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

* POST/compliance/executive\_dashboard/control\_health Compliance Control Health by Control Categories

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

* POST/compliance/executive\_dashboard/risk Compliance Risks By Cloud Accounts

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

* GET/compliance/\{tenant\_id}/assessment\_history/list List Compliance Control Assessment History

> 📘 Return Type
>
> * Add total\_count//Number of controls in the standard
> * Add page\_count//Page number
> * Add assessment\_history//list of assessment history entries.
> * Delete~~Total\_count~~//Number of controls in the standard
> * Delete~~Assessment\_records~~//list of assessment history enteries.

* POST/compliance/\{tenant\_id}/compliance\_control\_mapping/get\_assessment\_job\_details List compliance control mapping, get\_assessment\_job\_details

> 📘 Parameter
>
> * Add PolicyJobExecutionStatusRequest
>
> * Delete~~PolicyJobExecutionStatusRequestModel~~

> 📘 Return Type
>
> * Change total\_count
> * Change page\_count

* GET/compliance/\{tenant\_id}/compliance\_control\_mapping/get\_on\_audit\_entries List compliance control mapping, get\_on\_audit\_entries

> 📘 Return Type
>
> * Change total\_count

* POST/compliance/\{tenant\_id}/control\_mapping/on\_demand\_execute\_control Compliance On Demand Control\_execute

> 📘 Parameter
>
> * Add ComplianceControlRequest
> * Delete~~ComplianceControlReqModel~~

* POST/compliance/\{tenant\_id}/control\_mapping/on\_demand\_execute\_standard Compliance On Demand Standard\_execute

> 📘 Parameter
>
> * Add ComplianceStandardRequest
> * Delete~~ComplianceStandardReqModel~~

* GET/compliance/\{tenant\_id}/controls/list List Compliance Controls

> 📘 Parameter
>
> * tenant\_id Notes ~~Specify the tenant ID. This is a unique ID and can be retrieved using the List Tenants API.~~ change into Specify the tenant ID. This is a unique ID and can be retrieved using the List Tenants API.
> * Change tenant\_id

* GET/compliance/\{tenant\_id}/standards List Compliance Standards

> 📘 Parameter
>
> * Change valid\_service\_type

> 📘 Return Type
>
> * Add data.id//ID
> * Delete~~data.\_id~~//ID

* POST/compliance\_posture/detail\_for\_policy/\{policy\_id} List Compliance posture DetailsForPolicies

> 📘 Parameter
>
> * Add ComplianceDetailsForPoliciesRequest
>
> * Delete~~ComplianceDetailsForPoliciesReqModel~~

> 📘 Return Type
>
> * Delete~~status~~//success
> * Delete~~message~~//Compliance Posture Details For Policies

* GET/compliance\_posture/filters/by\_policy List Compliance Filter For Heatstack

> 📘 Return Type
>
> * Delete~~status~~//success
> * Delete~~message~~//compliance posture filters

* POST/compliance\_posture/summary\_by\_accounts List compliance\_posture summary\_by\_accounts

> 📘 Parameter
>
> * Add ComplianceSummaryRequest
>
> * Delete~~ComplianceSummaryReqModel~~

> 📘 Return Type
>
> * Add total\_count
> * Add page\_count//page count
> * Add page//page
> * Add records//records
> * Delete~~status~~//success
> * Delete~~message~~//compliance posture summary by cloud accounts
> * Delete~~data~~//Data of Compliance posture summary by cloud accounts

* POST/compliance\_posture/summary\_by\_policies List Compliance posture SummaryByPolicies

> 📘 Parameter
>
> * Add ComplianceSummaryByPoliciesRequest
>
> * Delete~~ComplianceSummaryByPoliciesReqModel~~

> 📘 Return Type
>
> * Delete~~status~~//success
> * Delete~~message~~//Compliance Posture By Policy

* POST/cost/cost\_savings/\{tenant\_id}/resolve\_recommendation/\{recommendation\_id} Resolve Cost Savings Recommendations

> 📘 Parameter
>
> * Add ResolveCostSavingsRecommendationsRequest
>
> * Delete~~ResolveRecommendationsRequest~~

> 📘 Return Type
>
> * Delete~~status~~//Status code of the resolve recommendation call
> * Delete~~message~~//Response message of the resolve recommendation call

* POST/cost/costoptimizer/optimizerate/license\_benefit/hub\_discounts License Benefit Hub Discounts

> 📘 Parameter
>
> * Change LicenseBenefitHubDiscountsRequest.cloud\_provider (Added Enum)

> 📘 Return Type
>
> * Change summary\_data.cloud\_provider (Added Enum)

* POST/cost/costoptimizer/optimizerate/license\_benefit/saving\_summary License Benefit Cost Savings Summary

> 📘 Parameter
>
> * Change LicenseBenefitSavingRequest.service\_names

* POST/cost/costoptimizer/optimizeusage/\{tenant\_id}/cloud\_account\_summary Overall Cloud Account Summary

> 📘 Return Type
>
> * Delete~~status~~//Response status on Account Summary
> * Delete~~message~~//Account Summary

* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/cloud\_accounts View Cloud Account\_ID and Cloud Account Name

> 📘 Parameter
>
> * Change service\_name

* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/filter View Tenant Wise Currency's Or Cloud Account Type

> 📘 Parameter
>
> * Change service\_name

> 📘 Return Type
>
> * Delete~~status~~//Response status on cloud account type and currency
> * Delete~~message~~//Cost optimization filter fetched successfully

* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/summary Tenant Wise Cost Summary

> 📘 Parameter
>
> * Change service\_name

> 📘 Return Type
>
> * Delete~~status~~//Response status on cost dashboard summary
> * Delete~~message~~//List dashboard summary

* POST/cost/costoptimizer/optimizeusage/\{tenant\_id}/view\_recommendations Resource Wise Recommendation(Savings) Data

> 📘 Return Type
>
> * Delete~~status~~//Response status on policy recommendation view
> * Delete~~message~~//Policy Recommendation View

* POST/cost/executive\_dashboard/cloud\_forecaster\_for\_six\_months Get cloud Forecaster for six months

> 📘 Parameter
>
> * Change CloudForecasterForSixMonthsRequest.filter.clouds

> 📘 Return Type
>
> * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/cost\_optimization\_by\_optimization\_types cost optimization by optimization type

> 📘 Parameter
>
> * Change CostOptimizationByOptimizationTypesRequest.filter.clouds

> 📘 Return Type
>
> * Change cloud\_provider (Added Enum)

* POST/cost/executive\_dashboard/cost\_optimization\_trend Get cost optimization trend

> 📘 Parameter
>
> * Change CostOptimizationTrendRequest.filter.clouds

> 📘 Return Type
>
> * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/cost\_trend\_by\_cloud Get Cost Trend By Cloud

> 📘 Return Type
>
> * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend-by-billing-type Get Cost Spend By Billing Type

> 📘 Return Type
>
> * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend-by-cloud Get Cost Spend By Cloud

> 📘 Return Type
>
> * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend-by-cloud-account Get Cost Spend By Cloud Account

> 📘 Return Type
>
> * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend\_by\_cloud\_resource\_category Get Cost Spend By Cloud and Resource Category

> 📘 Return Type
>
> * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend\_by\_cloud\_tenant Get Cost Spend By Cloud and Tenant

> 📘 Return Type
>
> * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend\_by\_region Get Cost Spend By Region

> 📘 Return Type
>
> * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/tagged\_and\_untagged\_spend\_by\_cloud Get Tagged and Untagged Spend Cloud Wise

> 📘 Parameter
>
> * Add TaggedAndUntaggedResourceByCloudRequest
> * Delete~~TaggedAndUntaggedResourceByCloudRequestModel~~

> 📘 Return Type
>
> * Delete~~cloud.cloud\_account\_id~~//cloud account id
> * Delete~~cloud.tagged\_spend~~//cost spend cloud wise for tagged
> * Delete~~cloud.tagged\_count~~//tagged resource count
> * Delete~~cloud.untagged\_spend~~//cost spend cloud wise for untagged
> * Delete~~cloud.untagged\_count~~//untagged resource count
> * Delete~~product\_category.resource\_type~~//resource type name
> * Delete~~product\_category.product\_category~~//product category name
> * Delete~~product\_category.tagged\_spend~~//tagged cost spend by product category
> * Delete~~product\_category.tagged\_count~~//tagged resource count
> * Delete~~product\_category.untagged\_spend~~//untagged cost spend by product category
> * Delete~~product\_category.untagged\_count~~//untagged resource count
> * Delete~~region.cloud\_account\_id~~//service account id
> * Delete~~region.region~~//region name
> * Delete~~region.tagged\_spend~~//region wise spend on tag
> * Delete~~region.tagged\_count~~//tagged resource count
> * Delete~~region.untagged\_spend~~//region wise spend on untagged
> * Delete~~region.untagged\_count~~//untagged resource count

* POST/cost/executive\_dashboard/tagged\_untagged\_trend\_cost\_trend Get Tag And Untag Cloudwise Trend

> 📘 Parameter
>
> * Add TaggedAndUntaggedCostTrendRequest
> * Delete~~TaggedAndUntaggedCostTrendRequestModel~~

* GET/cost/markups\_and\_discounts/\{tenant\_id}/list List Cost Markup Rules

> 📘 Return Type
>
> * Change service (Added Enum)

* PUT/cost/posture/account\_or\_tenant/visibility/cloud\_usage\_summary List Visibility Summary by Cloud Account Usage

> 📘 Parameter
>
> * Change ListIdentifierWiseRequest.service\_name (Added Enum)

* PUT/cost/posture/account\_or\_tenant/visibility/identifier\_wise\_cost List Visibility Summary by Identifier

> 📘 Parameter
>
> * Change ListIdentifierWiseRequest.service\_name (Added Enum)

* PUT/cost/posture/accounts List Dashboard Summary by Account

> 📘 Parameter
>
> * Add CostSummaryRequest
> * Delete~~CostSummaryReqModel~~

* POST/cost/posture/dashboard\_summary List Dashboard Summary by Account, Tenant, Service type

> 📘 Parameter
>
> * Change CostDashboardSummaryRequest.cost\_with\_markup
> * Change CostDashboardSummaryRequest.filter.account\_type
> * Change CostDashboardSummaryRequest.filter.service\_type
> * Change CostDashboardSummaryRequest.by\_billing\_freq

> 📘 Return Type
>
> * Change account\_usage.service\_type (Added Enum)

* PUT/cost/posture/ea\_view\_or\_csp\_view List Dashboard by Identifier

> 📘 Parameter
>
> * Add CostSummaryEAOrCSPRequest
> * Delete~~CostSummaryEAOrCSPReqModel~~

* PUT/cost/posture/ea\_view\_or\_csp\_view/visibility List Dashboard by EA or CSP View For Visibility

> 📘 Parameter
>
> * Add CostSummaryEAOrCSPVisibilityRequest
> * Delete~~CostSummaryEAOrCSPVisibilityReqModel~~

* PUT/cost/posture/tenants List Dashboard Summary by Tenant

> 📘 Parameter
>
> * Delete~~CostSummaryReqModelTenant.filter.account\_type~~//Type of cloud\_account\_type. Example 'account\_type':['master_account','linked_account','Pay_as_You_Go',Azure_CSP-Direct','Azure_CSP-InDirect','Enterprise','billing_account',linked_project_account']
> * Delete~~CostSummaryReqModelTenant.filter.cloud\_service~~//The name of the cloud service.for example, Azure,GCP,AWS.
> * Delete~~CostSummaryReqModelTenant.filter.total\_cost~~//Total cost for the usage.example range from:0, to:1000000
> * Delete~~CostSummaryReqModelTenant.filter.projected\_cost~~//Projected cost. example range from:0, to:1000000

* GET/cost/posture/\{tenant\_id}/get\_cost\_hierarchy Get Cost Hierarchy

> 📘 Parameter
>
> * service Notes ~~cloud service name~~ change into Select one from the supported services to display summary for that particular service
> * Change service

> 📘 Return Type
>
> * Delete~~status~~//Response status
> * Delete~~message~~//Response Message

* POST/cost/ri/recommendation List Recommendations

> 📘 Parameter
>
> * Change ListRIRecommendationsRequest.services

* GET/cost/ri/utilization/reservations List Cost Reservations & Utilization

> 📘 Parameter
>
> * date\_filter Notes ~~specify the date filter for which to fetch the data~~ change into Date Filter to select
> * Change service
> * Change date\_filter

* GET/cost/ri/utilization/\{cloud\_account\_id}/reservations/\{reservation\_id} List Cost Reservations & Utilization by Cloud Account

> 📘 Parameter
>
> * date\_filter Notes ~~specify the date filter for which to fetch the data~~ change into Date Filter to select
> * Change date\_filter

* POST/cost/schedule\_recommendation/dashboard/summary List Schedule Recommendation Account Dashboard Summary

> 📘 Parameter
>
> * Change ScheduleDashboardSummaryRequest.service\_name

* GET/cost/schedule\_recommendation/resource/\{tenant\_id}/recommendation\_summary List Schedule Recommendation Resource Dashboard Summary

> 📘 Parameter
>
> * Change service\_name

* POST/cost/service/filters List Service Filters

> 📘 Parameter
>
> * Add CostServiceFilterRequest
> * Delete~~CostServiceFilterRequestModel~~

* POST/cost\_anomaly/billing\_cost\_anomaly Get Account wise daily Billing Cost Anomaly

> 📘 Parameter
>
> * Change CostAnomalySummaryRequest.filter.clouds

* POST/cost\_anomaly/rule\_based\_cost\_anomaly Get Account wise daily Rule Cost Anomaly

> 📘 Parameter
>
> * Change CostAnomalySummaryRequest.filter.clouds

* POST/governance/account/settings/access/post/\{tenant\_id} Assessment Validation

> 📘 Parameter
>
> * Change AssessmentValidationRequest.category

* POST/governance/account/\{tenant\_id}/cloud\_account/\{cloud\_account\_id}/config\_validation Config Validation Details

> 📘 Parameter
>
> * Change ConfigValidationRequest.policy\_engine (Removed Enum)
> * Change ConfigValidationRequest.service\_name (Added Enum)

* PUT/governance/account/\{tenant\_id}/status/\{cloud\_account\_id}/\{action\_name} Enable or Disable Cloud Account

> 📘 Return Type
>
> * Delete~~message~~//Response message

* POST/governance/guardrails/policies/\{tenant\_id}/create Create Policy Schedules

> 📘 Return Type
>
> * Delete~~status~~//Status of the Create Schedule Call
> * Delete~~message~~//Message of the Create Schedule Call
> * Change schedule\_id

* DELETE/governance/guardrails/policies/\{tenant\_id}/delete/\{schedule\_id} Delete Policy Schedules

> 📘 Return Type
>
> * Delete~~status~~//Status of the Delete Schedule Call
> * Delete~~message~~//Message of the Delete Schedule Call

* PUT/governance/guardrails/policies/\{tenant\_id}/update/\{schedule\_id} Update Policy Schedules

> 📘 Return Type
>
> * Delete~~status~~//Status of the Update Schedule Call
> * Delete~~message~~//Message of the Update Schedule Call

* POST/governance/guardrails/\{tenant\_id}/policies Create Policy

> 📘 Parameter
>
> * Change CreatePolicyRequest.engine\_type (Removed Enum)
> * Change CreatePolicyRequest.cloud
> * Change CreatePolicyRequest.scope
> * Change CreatePolicyRequest.content\_type

* GET/governance/guardrails/\{tenant\_id}/policies List Policies

> 📘 Parameter
>
> * Change engine\_type

* POST/governance/guardrails/\{tenant\_id}/policies/batch Batch Policies

> 📘 Return Type
>
> * Add policy\_id//Policy Id is unique identifier of a policy
> * Add recommendation\_actions//Recommendation actions of the policy
> * Delete~~parameters.name~~//Name of the parameter
> * Delete~~parameters.is\_required~~//Whether the parameter is required.
> * Delete~~parameters.schema~~
> * Change services
> * Change engine\_type (Removed Enum)
> * Change recommendation\_description

* DELETE/governance/guardrails/\{tenant\_id}/policies/\{policy\_id} Delete Policy

> 📘 Return Type
>
> * Delete~~message~~//Delete Response message.

* PUT/governance/guardrails/\{tenant\_id}/policies/\{policy\_id} Update Policy

> 📘 Parameter
>
> * Add UpdatePolicyRequest
>
> * Delete~~UpdatePolicyRequestModel~~

> 📘 Return Type
>
> * Delete~~message~~//Response Message on update

* GET/governance/guardrails/\{tenant\_id}/policies/\{policy\_id} Describe Policy

> 📘 Return Type
>
> * Change scope

* POST/governance/guardrails/\{tenant\_id}/policies/\{policy\_id}/execute Execute Policy

> 📘 Parameter
>
> * Add PolicyExecuteRequest
> * Delete~~PolicyExecuteRequestModel~~

* GET/governance/guardrails/\{tenant\_id}/recommendations List Policy Recommendations

> 📘 Return Type
>
> * Delete~~recommendations.recommendation\_id~~//unique recommendation Id
> * Delete~~recommendations.recommendation\_name~~//recommendation name
> * Delete~~recommendations.policy\_id~~//list of policy ids for which the recommendation exists
> * Delete~~recommendations.status~~//resolution status of the recommendation the values will be open, resolved
> * Delete~~recommendations.impact~~//impact of recommended changes
> * Delete~~recommendations.classification~~//classified based on the kind of recommendation provided to the user can be cost, security etc
> * Delete~~recommendations.cloud\_account\_id~~//cloud account id impacted by the recommendation
> * Delete~~recommendations.cloud~~//cloud on which this account exits for which the recommendations exists
> * Delete~~recommendations.tenant\_name~~//tenant for which the recommendation exits
> * Delete~~recommendations.created\_at~~//UTC time at which the recommendation was created

* POST/governance/guardrails/\{tenant\_id}/recommendations/\{recommendation\_id} Execute Policy Recommendation

> 📘 Parameter
>
> * Add ExecuteRecommendationRequest
>
> * Delete~~ExecuteRecommendationRequestModel~~

> 📘 Return Type
>
> * Delete~~message~~//Execute policy response message
