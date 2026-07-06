---
title: External APIs 4.0 (2302)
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

* GET/budget/\{tenant\_id}/\{budget\_id}/budget\_history List Budget History
* DELETE/budget/\{tenant\_id}/\{budget\_id}/delete Delete Budget
* GET/budget/\{tenant\_id}/\{budget\_id}/view List Budget Detail
* GET/cost/schedule\_recommendation/resource/\{tenant\_id}/recommendation\_summary List Schedule Recommendation Resource Dashboard Summary
* GET/governance/account/\{tenant\_id}/validate\_summary Cloud Accounts Summary
* POST/governance/account/\{tenant\_id}/validate\_summary Validate Cloud Account Auth Credentials
* POST/cost/schedule\_recommendation/dashboard/summary List Schedule Recommendation Account Dashboard Summary

## What's Deprecated

* GET~~/budget/\{budget\_id}/budget\_history~~ List Budget History
* DELETE~~/budget/\{budget\_id}/delete~~ Delete Budget
* GET~~/budget/\{budget\_id}/view~~ List Budget Detail
* GET~~/cost/schedule\_recommendation/resource/summary~~ List Schedule Recommendation Resource Dashboard Summary
* POST~~/governance/account/\{tenant\_id}/create/validate\&summary~~ Validate Cloud Account Auth Credentials
* GET~~/governance/account/\{tenant\_id}/get/validate\&summary~~ Cloud Accounts Summary
* GET~~/cost/schedule\_recommendation/dashboard/summary~~ List Schedule Recommendation Account Dashboard Summary
* ~~X-Auth-user should be passed in header while authorizing the API’s~~
* ~~Tenantid should be passed in header.~~

## What's Changed

* POST/budget/dashboard/budget\_alert\_exceeds\_count View Count Budget Alert Exceeds Summary

> 📘 Parameter
>
> * Add BudgetSummaryReqModel.tenant\_ids//Tenant ids
> * Change BudgetSummaryReqModel.type

* POST/budget/dashboard/budget\_summary\_count View Count Budget Summary

> 📘 Parameter
>
> * Add BudgetSummaryReqModel.tenant\_ids//Tenant ids
> * Change BudgetSummaryReqModel.type

* POST/budget/dashboard/list\_budgets View Budget Dashboard

> 📘 Parameter
>
> * Add BudgetListReqModel.tenant\_ids//Tenant ids
> * Change BudgetListReqModel.cloud (Data Type)

> 📘 Return Type
>
> * Add budgets\_list.last\_threshold//last threshold
> * Add budgets\_list.budget\_engine//budget engine can be Cloud\_Native or System
> * Add budgets\_list.budget\_scope//budget scope
> * Add budgets\_list.budget\_scope\_details//scope of the budget further defined for each scope

* GET/compliance/\{tenant\_id}/compliance\_control\_mapping/compliance\_assessment\_summary ComplianceControl Mapping Report

> 📘 Parameter
>
> * service\_account\_id Notes ~~ID of the cloud account. This can be fetched from listcloudaccounts API~~ change into ID of the cloud account. This can be fetched from ListCloudAccounts API
> * Change service\_account\_id

* GET/compliance/\{tenant\_id}/compliance\_standards/\{cloud\_account\_id}/get\_configurations List Compliance Configurations

> 📘 Parameter
>
> * cloud\_account\_id Notes ~~ID of the cloud account. This can be fetched from listcloudaccounts API~~ change into ID of the cloud account. This can be fetched from ListCloudAccounts API
> * Change cloud\_account\_id

* GET/compliance/\{tenant\_id}/visibility List Compliance Visibility

> 📘 Parameter
>
> * cloud\_account\_id Notes ~~ID of the cloud account. This can be fetched from listcloudaccounts API~~ change into ID of the cloud account. This can be fetched from ListCloudAccounts API
> * Change cloud\_account\_id

* PUT/cost/cost\_savings/accounts/visibility/\{tenant\_id} List Cost Saving Recommendation

> 📘 Parameter
>
> * Add ListRecommendationsRequest
> * Delete~~ListRecommendationsRequestModel~~

* PUT/cost/cost\_savings/tenants/visibility/\{tenant\_id} List Cost Saving Recommendation by Tenant

> 📘 Parameter
>
> * Add ListRecommendationsTenantRequest
> * Delete~~ListRecommendationsTenantRequestModel~~

* POST/cost/costoptimizer/optimizeusage/\{tenant\_id}/cloud\_account\_summary Overall Cloud Account Summary

> 📘 Parameter
>
> * Add CostOptimizationCloudAccountSummaryRequest
> * Delete~~CostOptimizationReqCloudAccountSummary~~

> 📘 Return Type
>
> * Delete~~account\_summary.cloud\_account\_id~~//Cloud account id
> * Delete~~account\_summary.cloud\_account\_name~~//Cloud account name
> * Delete~~account\_summary.cloud\_account\_type~~//Cloud account type
> * Delete~~account\_summary.recommendation~~//Recommendations
> * Delete~~account\_summary.estimated\_cost~~//Estimated cost
> * Delete~~account\_summary.monthly\_cost\_savings~~//Monthly cost savings
> * Delete~~account\_summary.quarterly\_cost\_savings~~//Quarterly cost savings
> * Delete~~account\_summary.yearly\_cost\_savings~~//Yearly cost savings
> * Delete~~account\_summary.impacted\_resources~~//Impacted resources
> * Delete~~account\_summary.savings\_percentage~~//Savings percentage
> * Delete~~account\_summary.monthly\_cost\_saving\_info~~//Monthly cost saving information
> * Delete~~account\_summary.quarterly\_cost\_saving\_info~~//Quarterly cost saving information
> * Delete~~account\_summary.yearly\_cost\_saving\_info~~//Yearly cost saving information

* POST/cost/costoptimizer/optimizeusage/\{tenant\_id}/cloud\_account\_type Cloud Account Details

> 📘 Parameter
>
> * Add CostOptimizationCloudAccountTypeRequest
> * Delete~~CostOptimizationCloudAccTypeReqModel~~

* POST/cost/costoptimizer/optimizeusage/\{tenant\_id}/view\_recommendations Resource Wise Recommendation(Savings) Data

> 📘 Parameter
>
> * Add CostOptimizationViewRecommendationRequest
> * Delete~~CostOptimizationReqViewRecommendation~~

> 📘 Return Type
>
> * Delete~~recommendation\_data.cloud\_account\_id~~//Cloud account id
> * Delete~~recommendation\_data.recommendation\_id~~//Recommendation id
> * Delete~~recommendation\_data.resource\_name~~//Resource name
> * Delete~~recommendation\_data.resource\_type~~//Resource type
> * Delete~~recommendation\_data.resource\_id~~//Resource id
> * Delete~~recommendation\_data.status~~//Status
> * Delete~~recommendation\_data.summary~~//Summary
> * Delete~~recommendation\_data.impact\_level~~//Impact level
> * Delete~~recommendation\_data.estimated\_cost~~//Estimated cost
> * Delete~~recommendation\_data.region~~//Region
> * Delete~~recommendation\_data.estimated\_cost\_saving~~//Estimated cost saving
> * Delete~~recommendation\_data.optimization\_type~~//Optimization type
> * Delete~~recommendation\_data.recommended\_sku~~//Recommended SKU
> * Delete\~recommendation\_data.current\_sku\~\~//Current SKU
> * Delete~~recommendation\_data.savings\_percentage~~//Savings percentage
> * Delete~~recommendation\_data.estimated\_cost\_saving\_info~~//Estimated cost saving information

* PUT/cost/discounts/\{tenant\_id}/create Create Cost Discount Rule

> 📘 Parameter
>
> * Add CreateMarkupsRequest.markup\_type//Type of the discount. Example 'markup\_type': 'percentage'
> * Add CreateMarkupsRequest.markup\_percentage//Markup Percentage. Example 'markup\_percentage': 35
> * Delete~~CreateMarkupsRequest.discount\_type~~//Type of the discount. Example 'discount\_type': 'percentage'
> * Delete~~CreateMarkupsRequest.discount\_percentage~~//Discount Percentage. Example 'discount\_percentage': 35

* PUT/cost/markups/\{tenant\_id}/create Create Cost Markup Rule

> 📘 Parameter
>
> * Add CreateMarkupsRequest.markup\_type//Type of the discount. Example 'markup\_type': 'percentage'
> * Add CreateMarkupsRequest.markup\_percentage//Markup Percentage. Example 'markup\_percentage': 35
> * Delete~~CreateMarkupsRequest.discount\_type~~//Type of the discount. Example 'discount\_type': 'percentage'
> * Delete~~CreateMarkupsRequest.discount\_percentage~~//Discount Percentage. Example 'discount\_percentage': 35

* DELETE/cost/markups\_and\_discounts/\{tenant\_id}/delete Delete Cost Markup Rule

> 📘 Parameter
>
> * rule\_name change into required
> * Change rule\_name

* PUT/cost/ri\_markups/\{tenant\_id}/create Create Cost RI-Markup Rule

> 📘 Parameter
>
> * Add CreateMarkupsRequest.markup\_type//Type of the discount. Example 'markup\_type': 'percentage'
> * Add CreateMarkupsRequest.markup\_percentage//Markup Percentage. Example 'markup\_percentage': 35
> * Delete~~CreateMarkupsRequest.discount\_type~~//Type of the discount. Example 'discount\_type': 'percentage'
> * Delete~~CreateMarkupsRequest.discount\_percentage~~//Discount Percentage. Example 'discount\_percentage': 35

* GET/governance/account/\{tenant\_id}/compliance\_standards/\{cloud\_account\_id}/get\_configurations Assessment Compliance Validation

> 📘 Parameter
>
> * cloud\_account\_id Notes ~~ID of the cloud account. This can be fetched from listcloudaccounts API~~ change into ID of the cloud account. This can be fetched from ListCloudAccounts API
> * Change cloud\_account\_id

* POST/governance/account/\{tenant\_id}/create/\{cloud\_account\_id}/assessment\_validation\_result Assessment Validation Details

> 📘 Parameter
>
> * Change AssessmentValidationRequestDataModel.validation\_type

* POST/governance/account/\{tenant\_id}/create/\{cloud\_account\_id}/revalidate\_assessment Assessment Re-Validation

> 📘 Parameter
>
> * Change AssessmentValidationRequestDataModel.validation\_type

* POST/operations/anomaly\_detector/recommendations/\{tenant\_id}/list List Anomalies Recommendation

> 📘 Parameter
>
> * Add ListAnomalyRecommendationsRequest
> * Delete~~ListRecommendationsRequest~~

* DELETE/resource/business\_applications/applications/\{tenant\_id}/delete/\{application\_id} Delete Application in Business Application

> 📘 Parameter
>
> * application\_id Notes ~~specify the Application id of the Application to delete, Application id is unique can be obtained from the list Application api~~ change into Specify the Application id of the Application to delete, Application id is unique can be obtained from the list Application api
> * Change application\_id

* POST/resource/locks/\{tenant\_id}/lock\_config\_rule Create Resource Lock Config Rule

> 📘 Parameter
>
> * Add CreateResourceLockRequest.filters.zone//List zone of cloud account
> * Change CreateResourceLockRequest.filters.regions
> * Change CreateResourceLockRequest.filters.resource\_groups

* GET/\{tenant\_id}/assessment\_history Get compliance standard assessments

> 📘 Parameter
>
> * service\_account Notes ~~ID of the cloud account. This can be fetched from listcloudaccounts API~~ change into ID of the cloud account. This can be fetched from ListCloudAccounts API
> * Change service\_account
