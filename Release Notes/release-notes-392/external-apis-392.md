---
title: External APIs 3.9.2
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

* POST/governance/account/cloud\_accounts List Cloud Accounts
* POST/resource/tags/\{tenant\_id}/remediation Create Resource Tag Remediation
* POST/security/executive\_dashboard/threats/by\_cloud\_accounts Get Threat by Cloud Accounts 
* POST/security/executive\_dashboard/threats/by\_region Get Threat by Region 
* POST/security/executive\_dashboard/threats/trend\_by\_severity Get Threats by Trend POST/v1/chatbot Get Chat Bot Response Model
* POST/v1/cost/tags/batch Returns a batch of CostTag 
* POST/v1/cost/tags/list Returns a list of CostTag ids
* POST/v1/tag\_baselines/available\_tags/batch Returns a batch of AvailableTag
* POST/v1/tag\_baselines/available\_tags/list Returns a list of AvailableTags ids
* GET/v1/tag\_posture/snapshot/create Returns a TagPostureSnapshot 

## What's Deprecated

## What's Changed

* GET/access/posture/governance\_summary/list Get Access Summary Count 

> 📘 Parameter
>
> Change services

* GET/access/posture/governance\_summary\_dashboard Get Access Summary Dashboard Count

> 📘 Parameter
>
> Change services

* GET/access/posture/view\_violations Get Access Violations

> 📘 Parameter
>
> Change services

* POST/access/visibility/details Get Access Detail 

> 📘 Parameter
>
> Change services

* GET/access/visibility/filter Get Access Visibility Filter 

> 📘 Parameter
>
> Change services

* POST/alerts/\{tenant\_id}/post\_configure/\{cloud\_account\_id}/create\_alert\_configuration Create Alert Configuration Post On-Boarding 

> 📘 Parameter
>
> Change services

* POST/budget/create Create Budget 

> 📘 Parameter
>
> Change BudgetCreateUpdateReqModel.budget\_details.filters.tags

* POST/budget/dashboard/list\_budgets View Budget Dashboard 

> 📘 Parameter
>
> BudgetListReqModel.filters.budget\_frequency Change BudgetListReqModel.filters.amount\_from Change BudgetListReqModel.filters.amount\_to Change BudgetListReqModel.filters.actual\_amount\_from Change BudgetListReqModel.filters.actual\_amount\_to Change BudgetListReqModel.filters.forecasted\_amount\_from Change BudgetListReqModel.filters.forecasted\_amount\_to

* PUT/budget/update Update Budget  BudgetCreateUpdateReqModel.budget\_details.filters.tags 

> 📘 Parameter
>
> Change BudgetCreateUpdateReqModel.budget\_details.filters.tags

* GET/budget/\{budget\_id}/view List Budget Detail Return Type Change summary.budget\_details.filters.tags 
* GET/compliance/\{tenant\_id}/standards List Compliance Standards Parameter Add framework//true/false flag to fetch framework standards Return Type Add data.logo//Logo of standard 
* POST/cost/costoptimizer/optimizerate/license\_benefit/hub\_discounts License Benefit Hub Discounts Parameter Change LicenseBenefitHubDiscountsRequest.cloud\_provider (Added Enum) Return Type Change summary\_data.cloud\_provider (Added Enum) 
* POST/cost/costoptimizer/optimizerate/license\_benefit/saving\_summary License Benefit Cost Savings Summary Parameter Change LicenseBenefitSavingRequest.service\_names 
* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/cloud\_accounts View Cloud Account\_ID and Cloud Account Name Parameter Change service\_name 
* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/filter View Tenant Wise Currency's and Cloud Account Type Parameter Change service\_name 
* GET/cost/costoptimizer/optimizeusage/\{tenant\_id}/summary Tenant Wise Cost Summary Parameter Change service\_name 
* POST/cost/executive\_dashboard/budget\_drift Get Actual or Forecast Budget Drift Parameter Change BudgetDriftRequest.filter.clouds 
* POST/cost/executive\_dashboard/cloud\_forecaster\_for\_six\_months Get cloud Forecaster for six months Parameter Change CloudForecasterForSixMonthsRequest.filter.clouds Return Type Change cloud (Added Enum) 
* POST/cost/executive\_dashboard/cost\_anomalies\_by\_cloud Get Cost Spend By Cloud and Resource Category Parameter Change CostAnomalyByCloudRequest.filter.clouds 
* POST/cost/executive\_dashboard/cost\_optimization\_by\_optimization\_types cost optimization by optimization type Parameter Change CostOptimizationByOptimizationTypesRequest.filter.clouds Return Type Change cloud\_provider (Added Enum) 
* POST/cost/executive\_dashboard/cost\_optimization\_trend Get cost optimization trend Parameter Change CostOptimizationTrendRequest.filter.clouds Return Type Change cloud (Added Enum) 
* POST/cost/executive\_dashboard/cost\_trend\_by\_cloud Get Cost Trend By Cloud Parameter Change CostTrendByCloudRequest.filter.clouds Return Type Change cloud (Added Enum) 
* POST/cost/executive\_dashboard/spend-by-billing-type Get Cost Spend By Billing Type Parameter Change CostSpendByBillingTypeRequest.filter.clouds Return Type Change cloud (Added Enum) 
* POST/cost/executive\_dashboard/spend-by-cloud Get Cost Spend By Cloud Parameter Change CostSpendByCloudRequest.filter.clouds Return Type Change cloud POST/cost/executive\_dashboard/spend-by-cloud-account Get Cost Spend By Cloud Account Parameter Change CostSpendByCloudAccountRequest.filter.clouds Return Type Change cloud (Added Enum) 
* POST/cost/executive\_dashboard/spend\_by\_cloud\_resource\_category Get Cost Spend By Cloud and Resource Category Parameter Change CostSpendByCloudResourceCategoryRequest.filter.clouds Return Type Change cloud (Added Enum) 
* POST/cost/executive\_dashboard/spend\_by\_cloud\_tenant Get Cost Spend By Cloud and Tenant Parameter Change CostSpendByCloudTenantRequest.filter.clouds Return Type Change cloud (Added Enum) 
* POST/cost/executive\_dashboard/spend\_by\_region Get Cost Spend By Region Parameter Change CostSpendByRegionRequest.filter.clouds Return Type Change cloud 
* POST/cost/executive\_dashboard/tagged\_and\_untagged\_resources 
* Get Tagged and Untagged Resources Cost By Product Category Parameter Change TaggedUntaggedResourcesByProductCategoryRequest.filter.clouds POST/cost/executive\_dashboard/tagged\_and\_untagged\_spend\_by\_cloud Get Tagged and Untagged Spend Cloud Wise Parameter Change TaggedAndUntaggedResourceByCloudRequestModel.filter.clouds Return Type Add cloud.tagged\_count//tagged resource count Add cloud.untagged\_count//untagged resource count Add product\_category.tagged\_count//tagged resource count Add product\_category.untagged\_count//untagged resource count Add region.tagged\_count//tagged resource count Add region.untagged\_count//untagged resource count Deletetenant//tenant details 
* POST/cost/executive\_dashboard/tagged\_untagged\_trend\_cost\_trend Get Tag And Untag Cloudwise Trend Parameter Change TaggedAndUntaggedCostTrendRequestModel.filter.clouds Return Type Add tagged\_count//tagged resource count Add untagged\_count//untagged resource count 
* POST/cost/executive\_dashboard/top\_budgets Get Top Budget By Tenant Parameter Change TopBudgetByTenantRequest.filter.clouds 
* GET/cost/markups\_and\_discounts/\{tenant\_id}/list List Cost Markup Rules Parameter scope change into not required Change scope 
* PUT/cost/posture/account\_or\_tenant/visibility/cloud\_usage\_summary List Visibility Summary by Cloud Account Usage Parameter Change ListIdentifierWiseRequest.service\_name (Added Enum) 
* PUT/cost/posture/account\_or\_tenant/visibility/identifier\_wise\_cost List Visibility Summary by Identifier Parameter Change ListIdentifierWiseRequest.service\_name (Added Enum) 
* POST/cost/posture/dashboard\_summary List Dashboard Summary by Account, Tenant, Service type Parameter Change CostDashboardSummaryRequest.filter.service\_type Return Type Change account\_usage.service\_type (Added Enum) 
* POST/cost/ri/recommendation List Recommendations Parameter Change ListRIRecommendationsRequest.services 
* GET/cost/ri/utilization/reservations List Cost Reservations & Utilization Parameter Change service 
* GET/cost/schedule\_recommendation/dashboard/summary List Schedule Recommendation Account Dashboard Summary Parameter Change service\_name 
* GET/cost/schedule\_recommendation/resource/summary List Schedule Recommendation Resource Dashboard Summary Parameter Change service\_name 
* POST/cost/service/filters List Service Filters Parameter Change CostServiceFilterRequestModel.cloud\_name (Added Enum) 
* POST/cost\_anomaly/billing\_cost\_anomaly Get Account wise daily Billing Cost Anomaly Parameter Change CostAnomalySummaryRequest.filter.clouds Return Type Add details.product\_categories.anomaly\_type//Anomaly Type 
* POST/cost\_anomaly/rule\_based\_cost\_anomaly Get Account wise daily Rule Cost Anomaly Parameter Change CostAnomalySummaryRequest.filter.clouds 
* POST/operation/posture/dashboard\_summary List Operation Posture Details Parameter Change OperationPostureRequest.service\_name (Added Enum) 
* POST/operations/activity/\{tenant\_id}/create Create New Activity Configuration Parameter Change CreateActivityRequestModel.service (Added Enum) 
* GET/operations/activity/\{tenant\_id}/get\_configuration\_summary Get Activity Configuration Summary Parameter Change service 
* GET/operations/activity/\{tenant\_id}/list\_activity\_operations List Operations Activity Details by Resource & Resource Type Parameter Change service 
* POST/operations/anomaly\_detector/metric\_anomalies/\{tenant\_id}/list List Metric Anomalies Parameter Change ListMetricAnomaliesRequest.service (Added Enum) POST/operations/monitoring\_and\_alerts/monitoring\_templates/\{tenant\_id}/resource\_metric\_hierarchy\_configuration List Operations Resource Metric Hierarchy Configuration Parameter Change ResourceMetricHierarchyRequest.service (Added Enum) 
* GET/resource/inventory/\{tenant\_id}/cloud\_account Getting the resources cloud account details based on the tenant Parameter Change service\_name 
* POST/resource/inventory/\{tenant\_id}/count Get Inventory Count Parameter Change CategoryCountRequest.filters.service (Added Enum) 
* POST/resource/inventory/\{tenant\_id}/filters List Inventory Filters Parameter Change service\_name 
* POST/resource/inventory/\{tenant\_id}/resource\_listing Get Resource Listing Parameter Change ResourceListingRequest.cloud (Added Enum) 
* POST/resource/inventory/\{tenant\_id}/resources Get Inventory Details Parameter Change InventoryResourceDetailsRequest.filters.service (Added Enum) 
* GET/resource/posture/account\_or\_tenant/visibility List Resource Visibility Count Parameter Change cloud 
* GET/resource/posture/account\_or\_tenant/visibility/resources\_without\_locks\_or\_tags List Resource Visibility Details Parameter Change cloud 
* GET/resource/posture/list List Resource Posture Details Parameter Change service\_name 
* POST/resource/tags/\{tenant\_id}/remediation\_status/\{cloud} Get Resource Tag Remediation Status Parameter Add GetRemediationStatusRequestModel.service\_account\_id//service account id Add GetRemediationStatusRequestModel.service\_account\_name//service account name DeleteGetRemediationStatusRequestModel.cloud\_account\_id//cloud\_acccount\_id DeleteGetRemediationStatusRequestModel.cloud\_account\_name//cloud\_account\_name Change GetRemediationStatusRequestModel.resource\_category Change GetRemediationStatusRequestModel.resource\_type Change GetRemediationStatusRequestModel.resource Change GetRemediationStatusRequestModel.resource\_filter Change GetRemediationStatusRequestModel.resource\_id 
* POST/security/executive\_dashboard/vulnerabilities/by\_cloud\_account Get Vulnerability by Cloud Account Parameter Add SecurityDashboardByTrendRequest DeleteSecurityDashboardByTrend Return Type Add summary\_by\_accounts//Visibility of the vulnerabilities by Account Deletestatus//status response Deletemessage//message response Deletedata//Visibility of the vulnerabilities by findings\_type POST/security/executive\_dashboard/vulnerabilities/by\_region Get Vulnerability by Region Parameter Add SecurityDashboardByTrendRequest DeleteSecurityDashboardByTrend Return Type Add summary\_by\_cloudprovider//Visibility of the vulnerabilities by Account Deletestatus//status response Deletemessage//message response Deletedata//Visibility of the vulnerabilities by findings\_type POST/security/executive\_dashboard/vulnerabilities/trend\_by\_severity Get Vulnerability by Trend Parameter Add SecurityDashboardByTrendRequest DeleteSecurityDashboardByTrend Return Type Add summary\_by\_month//Visibility of the vulnerabilities by Month Deletestatus//status response Deletemessage//message response Deletedata//Visibility of the vulnerabilities by findings\_type 
* GET/security/posture/visibility/\{tenant\_id}/get/vulnerability List Security Vulnerability Details Parameter Change services Return Type Add findings\_type//Visibility of the vulnerabilities by findings\_type Add resource\_types//Visibility of the vulnerabilities by resource\_types Add cloud\_accounts//Visibility of the vulnerabilities by cloud\_accounts Add count\_summary//Visibility of the vulnerabilities by count\_summary Deletedata//Visibility of the vulnerabilities by findings\_type 
* GET/security/posture/visibility/\{tenant\_id}/get/\{action\_name} List Security Visibility Details Parameter Change services 
* GET/security/posture/\{tenant\_id}/get/securityops/\{action\_name} Get Security Posture Details by Cloud Account & Cloud Service Provider Parameter Change service\_name 
* PUT/users/change\_time\_zone/\{user\_id} Change Timezone Parameter DeleteChangeTimezoneRequest.current\_timezone\_id//Current timezone set for the user. If you are unaware of the current timezone, use authToken or describeUser opertion to know the timezone id. Timezone ID can be Asia/Kolkata, Asia/Dubai and so on 
* GET/users/filter-options List Users Return Type Change tenants.cloud\_providers.cloud (Added Enum) 
* POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/cloud\_account/list Returns a list of TagPostureCloudAccountSummary identifiers based on input filters Parameter Change TagPostureSummaryListRequest.filters.filter.clouds 
* POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/resource/list Returns a list of TagPostureResourceSummary identifiers based on input filters Parameter Change TagPostureSummaryListRequest.filters.filter.clouds 
* POST/v1/tag\_posture/snapshot/list Returns a list of TagPostureSnapshot ids Parameter Add TagPostureSnapshotListRequest.filters//Filters for the request
* GET/v1/user\_details Get User session and roles details Return Type Add banner\_logo//Banner logo.
