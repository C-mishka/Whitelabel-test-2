---
title: External APIs 4.1 (2303 - 2304)
excerpt: Released August 9, 2023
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

* PUT/cost/markups\_and\_discounts/\{tenant\_id}/create Create Cost Markup Rule
* PUT/cost/markups\_and\_discounts/\{tenant\_id}/update Update Cost Markup Rule
* POST/governance/guardrails/\{tenant\_id}/policies/batch Batch Policies
* POST/governance/guardrails/\{tenant\_id}/policies/validate\_parameters Validate parameters for a given policy
* GET/operations/activity/\{tenant\_id}/list/\{cloud\_account\_id} List Activities Based on Activity Configuration
* POST/resource/tags/get\_tag\_keys List Tags from Resources
* POST/user\_groups/summary/batch User Group Batch
* POST/users/summary/batch User Batch
* POST/v1/attachment/batch Get Attachments
* POST/v1/attachment/create Create new Attachment
* GET/v1/attachment/item/\{attachment\_id} Update an Attachment
* POST/v1/attachment/item/\{attachment\_id} Update an Attachment
* POST/v1/attachment/item/\{attachment\_id}/stream Upload an Attachment
* GET/v1/attachment/item/\{attachment\_id}/stream/\{file\_name} Download an Attachment
* POST/v1/aws-security-hub/configuration Update AWS Security Hub Configuration
* POST/v1/aws-security-hub/dashboard/findings/batch Returns a batch of Findings
* POST/v1/aws-security-hub/dashboard/findings/list Returns a list AWS Security Hub Findings ids
* POST/v1/aws-security-hub/findings/filters/product\_name Returns list of AWS securityhub finding product names with all possible filter values for the given tenant
* POST/v1/aws-security-hub/findings/filters/region Returns list of AWS securityhub finding Region with all possible filter values for the given cloud accounts
* POST/v1/aws-security-hub/findings/filters/resource Returns list of AWS securityhub finding resource with all possible filter values for the given tenant
* POST/v1/aws-security-hub/findings/filters/severity Returns list of AWS securityhub finding severity with all possible filter values for the given tenant
* GET/v1/aws-security-hub/\{cloud\_account\_id}/configuration Get AWS Security Hub Configuration
* GET/v1/aws-security-hub/\{cloud\_account\_id}/permission\_validation/check Get AWS Security Hub Permission Validation Results
* GET/v1/aws-security-hub/\{cloud\_account\_id}/permission\_validation/start Trigger AWS Security Hub Permission Validation
* GET/v1/aws-security-hub/\{cloud\_account\_id}/sync Get AWS Security Hub Sync Details
* POST/v1/azure-devops/dashboard/buildlogs/list List the available logs associated with build in AzureDevops
* POST/v1/azure-devops/dashboard/builds/list List the available builds under pipelines in AzureDevops
* POST/v1/azure-devops/dashboard/buildworkitems/list List the available workitems associated with build in AzureDevops
* POST/v1/azure-devops/dashboard/pipelines/list List the available projects under account in AzureDevops
* POST/v1/azure-devops/dashboard/projects/list List the available project under AzureDevops
* POST/v1/integrations/servicenow/cmdb\_config/create Create ServiceNow CMDB Configuration
* POST/v1/integrations/servicenow/cmdb\_config/delete Delete ServiceNow CMDB Configuration
* POST/v1/integrations/servicenow/cmdb\_config/list List ServiceNow CMDB Configurations
* POST/v1/integrations/servicenow/cmdb\_config/list\_cmdb\_ci\_class\_attributes List ServiceNow CMDB CI Class Attributes
* POST/v1/integrations/servicenow/cmdb\_config/list\_cmdb\_ci\_classes List ServiceNow CMDB CI Classes
* POST/v1/integrations/servicenow/cmdb\_config/list\_inventory\_attributes List Inventory Attributes for Resource
* POST/v1/integrations/servicenow/cmdb\_config/update Update ServiceNow CMDB Configuration
* POST/v1/integrations/servicenow/cmdb\_config/view View ServiceNow CMDB Configuration
* POST/v1/integrations/servicenow/cmdb\_config/view\_hierarchy View Cloud Schema Hierarchy
* GET/v1/integrations/servicenow/cmdb\_sync/progress/\{cloud\_account\_id} Cmdb Sync Progress
* POST/v1/integrations/servicenow/cmdb\_sync/trigger Trigger CMDB sync
* POST/v1/master\_accounts
* POST/v1/master\_accounts/batch
* GET/v1/master\_accounts/item/\{master\_account\_id} Master Account View
* DELETE/v1/master\_accounts/item/\{master\_account\_id} Master Account Delete
* POST/v1/master\_accounts/list
* GET/v1/master\_accounts/\{master\_account\_id}/tenants Tenant List by Master Account
* GET/v1/master\_accounts/\{master\_account\_id}/user\_groups User Group List By Master Account
* POST/v1/roles/summary/batch Role Batch
* POST/v1/runbook/\{tenant\_id}/AWS/automation/\{automation\_id}
* DELETE/v1/runbook/\{tenant\_id}/AWS/automation/\{execution\_id}
* POST/v1/runbook/\{tenant\_id}/AWS/command/\{command\_id}
* DELETE/v1/runbook/\{tenant\_id}/AWS/command/\{instance\_id}
* POST/v1/runbook/\{tenant\_id}/AWS/document/\{document\_id}/versions/batch
* GET/v1/runbook/\{tenant\_id}/AWS/document/\{document\_id}/versions/history
* GET/v1/runbook/\{tenant\_id}/AWS/document/\{document\_type}/filters
* POST/v1/runbook/\{tenant\_id}/AWS/documents/batch
* POST/v1/runbook/\{tenant\_id}/AWS/documents/execution/batch
* POST/v1/runbook/\{tenant\_id}/AWS/documents/execution/list
* POST/v1/runbook/\{tenant\_id}/AWS/documents/list
* GET/v1/runbook/\{tenant\_id}/AWS/execution/filters
* POST/v1/runbook/\{tenant\_id}/AWS/execution/group/batch
* POST/v1/runbook/\{tenant\_id}/AWS/execution/group/list
* POST/v1/runbook/\{tenant\_id}/AWS/execution/instance/batch
* POST/v1/runbook/\{tenant\_id}/AWS/execution/instance/list
* POST/v1/runbook/\{tenant\_id}/AWS/execution/step/batch
* GET/v1/runbook/\{tenant\_id}/AWS/execution/step/list/\{execution\_id}
* GET/v1/user/switch\_account/\{master\_account\_id} Get Access Token
* POST/v1/user\_delegation/master\_accounts/\{master\_account\_id}/rules Create User Delegation
* POST/v1/user\_delegation/master\_accounts/\{master\_account\_id}/rules/batch Batch User Delegation
* PUT/v1/user\_delegation/master\_accounts/\{master\_account\_id}/rules/item/\{rule\_id} Update User Delegation
* DELETE/v1/user\_delegation/master\_accounts/\{master\_account\_id}/rules/item/\{rule\_id} Delete User Delegation
* POST/v1/user\_delegation/master\_accounts/\{master\_account\_id}/rules/list List User Delegation
* GET/v1/user\_delegation/master\_accounts/\{master\_account\_id}/rules/refresh Refresh User Delegation
* GET/v1/user\_delegation/report/\{user\_id} Get User Delegation Report
* POST/v1/users/invite Invite User
* POST/v1/well-architected-framework/assessment-definition/batch Get Dashboard Versions
* POST/v1/well-architected-framework/assessment-definition/create Create new Assessment
* GET/v1/well-architected-framework/assessment-definition/item/\{assessment\_id} Get Assessment Definition
* DELETE/v1/well-architected-framework/assessment-definition/item/\{assessment\_id} Delete Assessment Definition
* GET/v1/well-architected-framework/assessment-definition/item/\{assessment\_id}/history Get the history of an Assessment Definition
* POST/v1/well-architected-framework/assessment-definition/item/\{assessment\_id}/set-state Set state of Assessment Definition
* POST/v1/well-architected-framework/assessment-definition/list Filter Assessment Definitions
* POST/v1/well-architected-framework/assessment-run-history/batch Get a batch of Assessment Run History details
* POST/v1/well-architected-framework/assessment-run-history/item/\{assessment\_run\_history\_id}/violations Get a list of RecordIdentity for resources that have violated the given policy job
* POST/v1/well-architected-framework/assessment-run-history/list Get the history IDs for the given filters
* POST/v1/well-architected-framework/assessment-run-question/batch Get a batch of Assessment Run History Question details
* POST/v1/well-architected-framework/assessment-run-question/list Get the Question IDs for the given filters
* POST/v1/well-architected-framework/assessment-run-report/create Schedule the generation of a report for an assessment run
* POST/v1/well-architected-framework/assessment-run-report/item/\{report\_id} Fetch an assessment run report by ID
* POST/v1/well-architected-framework/assessment-run/batch Get a batch of assessment run details
* POST/v1/well-architected-framework/assessment-run/create Start an assessment run for the assessment definition
* GET/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id} Fetch the details for an assessment run by ID
* POST/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id}/answer Answer a question or best practice
* POST/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id}/milestone Create a milestone - take snapshot of the current state of assessment run including state of questions, best practices, comments and attachments associated alongside
* POST/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id}/scan Start a scan for an assessment run using the given context
* POST/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id}/set-state Set the state for an assessment run
* POST/v1/well-architected-framework/assessment-run/list Get all assessment run IDs for the given filters
* POST/v1/well-architected-framework/assessment-version/batch Get Assessment Versions
* POST/v1/well-architected-framework/assessment-version/create Create new Assessment Definition Version
* GET/v1/well-architected-framework/assessment-version/item/\{version\_id} Get Assessment Definition Version
* GET/v1/well-architected-framework/assessment-version/item/\{version\_id}/make-head Make Assessment Definition Version the Head version
* GET/v1/well-architected-framework/assessment-version/item/\{version\_id}/make-release Make Assessment Definition Version the Release version
* GET/v1/well-architected-framework/assessment-version/item/\{version\_id}/set-state Set state of Assessment Definition Version
* POST/v1/well-architected-framework/assessment-version/parseImport Parse Assessment Definition Version
* POST/v1/well-architected-framework/\{tenant\_id}/best-practice/batch Batch Best Practices
* POST/v1/well-architected-framework/\{tenant\_id}/best-practice/create Best practices Create
* POST/v1/well-architected-framework/\{tenant\_id}/best-practice/update Best practice Update
* POST/v1/well-architected-framework/\{tenant\_id}/framework/batch Batch Frameworks
* POST/v1/well-architected-framework/\{tenant\_id}/framework/create Framework Create
* GET/v1/well-architected-framework/\{tenant\_id}/framework/list List Frameworks
* POST/v1/well-architected-framework/\{tenant\_id}/framework/update Framework Update
* DELETE/v1/well-architected-framework/\{tenant\_id}/framework/\{framework\_id}/delete Framework Delete
* POST/v1/well-architected-framework/\{tenant\_id}/pillar/create Add pillars to a framework
* POST/v1/well-architected-framework/\{tenant\_id}/pillar/update Pillar update
* POST/v1/well-architected-framework/\{tenant\_id}/policy-params/get Get execution parameters for policy mapped to WAF framework
* POST/v1/well-architected-framework/\{tenant\_id}/policy-params/set Configure execution parameters for policy mapped to WAF framework
* POST/v1/well-architected-framework/\{tenant\_id}/question/batch Batch Questions
* POST/v1/well-architected-framework/\{tenant\_id}/question/create Create Questions for a pillar of a framework
* POST/v1/well-architected-framework/\{tenant\_id}/question/update Question Update
* POST/v1/workload-definition/batch Get Dashboard Versions
* POST/v1/workload-definition/create Create new Workload
* GET/v1/workload-definition/item/\{workload\_id} Get Workload Definition
* DELETE/v1/workload-definition/item/\{workload\_id} Delete Workload Definition
* GET/v1/workload-definition/item/\{workload\_id}/history Get the history of a Workload Definition
* POST/v1/workload-definition/item/\{workload\_id}/set-state Set state of Workload Definition
* POST/v1/workload-definition/list Filter Workload Definitions
* POST/v1/workload-query/execute Returns a list of Resource identifiers based on input query
* POST/v1/workload-query/resource/batch Returns a list of ServiceResourceInventory
* POST/v1/workload-query/resource/filters/region Returns list of WorkloadServiceResourceRegion with all possible filter values for the given cloud accounts
* GET/v1/workload-query/resource/filters/service-resource Returns list of WorkloadServiceResource with all possible filter values
* POST/v1/workload-version/batch Get Workload Versions
* POST/v1/workload-version/create Create new Workload Definition Version
* GET/v1/workload-version/item/\{version\_id} Get Workload Definition Version
* GET/v1/workload-version/item/\{version\_id}/make-head Make Workload Definition Version the Head version
* GET/v1/workload-version/item/\{version\_id}/make-release Make Workload Definition Version the Release version
* POST/v1/workload-version/parseImport Parse Workload Definition Version
* DELETE/resource/locks/\{tenant\_id}/lock\_config\_rule Delete Resource Lock Config Rule
* DELETE/resource/tags/\{tenant\_id}/tag\_config\_rule Delete Resource Tag Config Rule

## What's Deprecated

* POST~~/compliance/\{tenant\_id}/control\_mapping/on\_demand\_bestpractice~~ Compliance On Demand Bestpractice execute
* POST~~/compliance/\{tenant\_id}/control\_mapping/on\_demand\_workload\_execute~~ Compliance On Demand workload\_execute
* PUT~~/cost/discounts/\{tenant\_id}/create~~ Create Cost Discount Rule
* PUT~~/cost/discounts/\{tenant\_id}/update~~ Update Cost Discount Rule
* PUT~~/cost/markups/\{tenant\_id}/create~~ Create Cost Markup Rule
* PUT~~/cost/markups/\{tenant\_id}/update~~ Update Cost Markup Rule
* PUT~~/cost/ri\_markups/\{tenant\_id}/create~~ Create Cost RI-Markup Rule
* PUT~~/cost/ri\_markups/\{tenant\_id}/update~~ Update Cost RI-Markup Rule
* GET~~/operations/activity/\{tenant\_id}/list/\{cloud\_account\_id}/\{action\_name}~~ List Activities Based on Activity Configuration
* POST~~/resource/tags/\{tenant\_id}/get\_tag\_keys~~ List Tags from Resources

## What's Changed

* POST/budget/create Create Budget
  > 📘 Parameter
  >
  > * Change BudgetCreateUpdateReqModel.budget\_frequency
  > * Change BudgetCreateUpdateReqModel.budget\_amount.planned\_budget\_limit.month

* POST/budget/dashboard/list\_budgets View Budget Dashboard

  > 📘 Parameter
  >
  > * Change BudgetListReqModel.cloud (Data Type)
  >
  > * Change BudgetListReqModel.cloud\_account\_id

  > 📘 Return Type
  >
  > * Change budgets\_list.budget\_scope\_details.clouds

* PUT/budget/update Update Budget

  > 📘 Parameter
  >
  > * Change BudgetCreateUpdateReqModel.budget\_frequency
  > * Change BudgetCreateUpdateReqModel.budget\_amount.planned\_budget\_limit.month

* GET/budget/\{tenant\_id}/\{budget\_id}/view List Budget Detail
  > 📘 Return Type
  >
  > * Change summary.budget\_amount.planned\_budget\_limit.month

* POST/compliance/executive\_dashboard/compliance Compliance Security Dashboard Summary

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

* POST/compliance/executive\_dashboard/control\_health Compliance Control Health by Control Categories

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

* POST/compliance/executive\_dashboard/risk Compliance Risks By Cloud Accounts

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

* GET/compliance/\{tenant\_id}/mapping/list List Compliance Control Mappings

  > 📘 Parameter
  >
  > * compliance\_uri change into not required
  > * Change compliance\_uri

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

* POST/cost/costoptimizer/optimizeusage/\{tenant\_id}/view\_recommendations Resource Wise Recommendation(Savings) Data

  > 📘 Return Type
  >
  > * Add recommendation\_data.resource\_recommendation\_id//Identifier for resource recommendation
  > * Delete~~recommendation\_data.cloud\_account\_id~~//Cloud account id

* POST/cost/executive\_dashboard/budget\_drift Get Actual or Forecast Budget Drift

  > 📘 Parameter
  >
  > * Change BudgetDriftRequest.filter.clouds

* POST/cost/executive\_dashboard/cloud\_forecaster\_for\_six\_months Get cloud Forecaster for six months

  > 📘 Parameter
  >
  > * Change CloudForecasterForSixMonthsRequest.filter.clouds

  > 📘 Return Type
  >
  > * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/cost\_anomalies\_by\_cloud Get Cost Spend By Cloud and Resource Category

  > 📘 Parameter
  >
  > * Change CostAnomalyByCloudRequest.filter.clouds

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

  > 📘 Parameter
  >
  > * Change CostTrendByCloudRequest.filter.clouds

  > 📘 Return Type
  >
  > * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend-by-billing-type Get Cost Spend By Billing Type

  > 📘 Parameter
  >
  > * Change CostSpendByBillingTypeRequest.filter.clouds

  > 📘 Return Type
  >
  > * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend-by-cloud Get Cost Spend By Cloud

  > 📘 Parameter
  >
  > * Change CostSpendByCloudRequest.filter.clouds

  > 📘 Return Type
  >
  > * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend-by-cloud-account Get Cost Spend By Cloud Account

  > 📘 Parameter
  >
  > * Change CostSpendByCloudAccountRequest.filter.clouds

  > 📘 Return Type
  >
  > * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend\_by\_cloud\_resource\_category Get Cost Spend By Cloud and Resource Category

  > 📘 Parameter
  >
  > * Change CostSpendByCloudResourceCategoryRequest.filter.clouds

  > 📘 Return Type
  >
  > * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend\_by\_cloud\_tenant Get Cost Spend By Cloud and Tenant

  > 📘 Parameter
  >
  > * Change CostSpendByCloudTenantRequest.filter.clouds

  > 📘 Return Type
  >
  > * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/spend\_by\_region Get Cost Spend By Region

  > 📘 Parameter
  >
  > * Change CostSpendByRegionRequest.filter.clouds

  > 📘 Return Type
  >
  > * Change cloud (Added Enum)

* POST/cost/executive\_dashboard/tagged\_and\_untagged\_resources Get Tagged and Untagged Resources Cost By Product Category

  > 📘 Parameter
  >
  > * Change TaggedUntaggedResourcesByProductCategoryRequest.filter.clouds

* POST/cost/executive\_dashboard/tagged\_and\_untagged\_spend\_by\_cloud Get Tagged and Untagged Spend Cloud Wise

  > 📘 Parameter
  >
  > * Change TaggedAndUntaggedResourceByCloudRequestModel.filter.clouds

* POST/cost/executive\_dashboard/tagged\_untagged\_trend\_cost\_trend Get Tag And Untag Cloudwise Trend

  > 📘 Parameter
  >
  > * Change TaggedAndUntaggedCostTrendRequestModel.filter.clouds

* POST/cost/executive\_dashboard/top\_budgets Get Top Budget By Tenant

  > 📘 Parameter
  >
  > * Change TopBudgetByTenantRequest.filter.clouds

* DELETE/cost/markups\_and\_discounts/\{tenant\_id}/delete Delete Cost Markup Rule

  > 📘 Return Type
  >
  > * Add name//Deleted Rule name
  > * Delete~~status~~//Status of the delete rule call
  > * Delete~~message~~//Message of the delete rule call
  > * Delete~~data~~//Deleted Rule name

* GET/cost/markups\_and\_discounts/\{tenant\_id}/list List Cost Markup Rules

  > 📘 Return Type
  >
  > * Add start\_date//Start date of the rule
  > * Add end\_date//End date for that rule
  > * Add rule\_name//Rule name. Enter an existing Rule name or else a new one will be created
  > * Add rule\_scope//Scope of the rule. This field cannot be updated use the same Rule Scope. If you want to update this create a new Rule
  > * Add rule\_type//Type of the markup/discount rule
  > * Add is\_active//States if the rule is active or not
  > * Add markup\_type//Type of the markup
  > * Add markup\_amount//Markup/Discount amount depending on the markup type selected
  > * Add service//Cloud Provider to select
  > * Add applicable\_to//It is applicable to which cloud account or tenant based on rule scope. Cloud account Id can be retrieved from api(/governance/account/\{tenant\_id}/get/cloud\_accounts) This field cannot be updated enter the same one as entered before If you want to update this create a new Rule
  > * Delete~~data~~//End date for that markup

* PUT/cost/posture/account\_or\_tenant/visibility/cloud\_usage\_summary List Visibility Summary by Cloud Account Usage

  > 📘 Parameter
  >
  > * Change ListIdentifierWiseRequest.date\_filter
  > * Change ListIdentifierWiseRequest.service\_name (Added Enum)

* PUT/cost/posture/account\_or\_tenant/visibility/identifier\_wise\_cost List Visibility Summary by Identifier

  > 📘 Parameter
  >
  > * Change ListIdentifierWiseRequest.date\_filter
  > * Change ListIdentifierWiseRequest.service\_name (Added Enum)

* POST/cost/posture/dashboard\_summary List Dashboard Summary by Account, Tenant, Service type

  > 📘 Parameter
  >
  > * Change CostDashboardSummaryRequest.date\_filter
  > * Change CostDashboardSummaryRequest.filter.service\_type

  > 📘 Return Type
  >
  > * Change account\_usage.service\_type (Added Enum)

* PUT/cost/posture/service\_type List Dashboard Summary by Cloud

  > 📘 Parameter
  >
  > * Change CostSummaryDataReqServiceType.date\_filter

* GET/cost/posture/\{tenant\_id}/get\_cost\_hierarchy Get Cost Hierarchy

  > 📘 Parameter
  >
  > * date\_filter Notes ~~specify the date filter for which to fetch the data~~ change into Date Filter to select
  > * Change date\_filter

* POST/cost/ri/recommendation List Recommendations

  > 📘 Parameter
  >
  > * Change ListRIRecommendationsRequest.services

* POST/cost/schedule\_recommendation/dashboard/summary List Schedule Recommendation Account Dashboard Summary

  > 📘 Parameter
  >
  > * Change ScheduleDashboardSummaryRequest.service\_name

* POST/cost/service/filters List Service Filters

  > 📘 Parameter
  >
  > * Change CostServiceFilterRequestModel.cloud\_name (Added Enum)

* POST/cost\_anomaly/billing\_cost\_anomaly Get Account wise daily Billing Cost Anomaly

  > 📘 Parameter
  >
  > * Change CostAnomalySummaryRequest.filter.clouds

* POST/cost\_anomaly/rule\_based\_cost\_anomaly Get Account wise daily Rule Cost Anomaly

  > 📘 Parameter
  >
  > * Change CostAnomalySummaryRequest.filter.clouds

* POST/governance/account/cloud\_accounts List Cloud Accounts

  > 📘 Parameter
  >
  > * Change CloudAccountListRequest.cloud\_name (Added Enum)

* POST/governance/account/\{tenant\_id}/create/cloud\_accounts On-board Cloud Accounts

  > 📘 Parameter
  >
  > * Change CloudAccountCreateRequestModel.currency
  > * Change CloudAccountCreateRequestModel.metadata (Data Type)
  > * Change CloudAccountCreateRequestModel.auth\_values (Data Type)

* GET/governance/account/\{tenant\_id}/get/cloud\_accounts List Cloud Accounts

  > 📘 Parameter
  >
  > * Add resource\_catalog\_allowed//Resource catalog enabled or not

* PUT/governance/account/\{tenant\_id}/update/\{cloud\_account\_id} Update Cloud Account

  > 📘 Parameter
  >
  > * Delete~~CloudAccountUpdateRequestModel.currency~~//Currency by which the cloud account cost is estimated.
  > * Change CloudAccountUpdateRequestModel.preferred\_regions (Data Type)
  > * Change CloudAccountUpdateRequestModel.auth\_values (Data Type)

* POST/governance/guardrails/\{tenant\_id}/policies Create Policy

  > 📘 Parameter
  >
  > * Change CreatePolicyRequest.engine\_type (Added Enum)

* PUT/governance/guardrails/\{tenant\_id}/policies/\{policy\_id} Update Policy

  > 📘 Parameter
  >
  > * Change UpdatePolicyRequestModel.engine\_type (Added Enum)

* POST/operation/automation/templates/\{tenant\_id} Create Template

  > 📘 Parameter
  >
  > * Change CreateTemplateReq.engine\_type

* PUT/operation/automation/\{tenant\_id}/templates/\{template\_id} Update Template

  > 📘 Parameter
  >
  > * Change CreateTemplateReq.engine\_type

* POST/operation/posture/dashboard\_summary List Operation Posture Details For Mobile Site

  > 📘 Parameter
  >
  > * Change OperationPostureRequest.service\_name (Added Enum)

* POST/operations/activity/\{tenant\_id}/create Create New Activity Configuration

  > 📘 Parameter
  >
  > * Change CreateActivityRequestModel.service (Added Enum)

* GET/operations/activity/\{tenant\_id}/list\_activity\_operations List Operations Activity Details by Resource & Resource Type

  > 📘 Parameter
  >
  > * resource Notes ~~Resource name of the corresponding cloud service~~ change into Resource name of the corresponding cloud service. Resource can be fetched from Get Resource Detail API
  > * resource\_type Notes ~~Resource type of the corresponding cloud service~~ change into Resource type of the corresponding cloud service. Resource Type can be obtained from List Operation Visibility Details
  > * Change resource
  > * Change resource\_type

* POST/operations/anomaly\_detector/metric\_anomalies/\{tenant\_id}/list List Metric Anomalies

  > 📘 Parameter
  >
  > * Change ListMetricAnomaliesRequest.service (Added Enum)

* POST/operations/monitoring\_and\_alerts/cloud\_accounts/\{tenant\_id}/view\_applied View Applied Operations Alert Configuration

  > 📘 Parameter
  >
  > * Change ViewAppliedRequest.monitoring\_template\_uri
  > * Change ViewAppliedRequest.cloud\_account\_id
  > * Change ViewAppliedRequest.resource\_type
  > * Change ViewAppliedRequest.resource
  > * Change ViewAppliedRequest.metric\_name
  > * Change ViewAppliedRequest.criticality
  > * Change ViewAppliedRequest.metric\_type
  > * Change ViewAppliedRequest.status

  > 📘 Return Type
  >
  > * Change applied\_records (Data Type)

* POST/operations/monitoring\_and\_alerts/monitoring\_templates/\{tenant\_id}/resource\_metric\_hierarchy\_configuration List Operations Resource Metric Hierarchy Configuration

  > 📘 Parameter
  >
  > * Change ResourceMetricHierarchyRequest.service (Added Enum)

* POST/operations/trend\_analysis/patch\_compliance Patch Compliance Report

  > 📘 Parameter
  >
  > * Add PatchComplianceReportReq
  > * Delete~~PathComplianceReportReq~~

* POST/resource/inventory/\{tenant\_id}/count Get Inventory Count

  > 📘 Parameter
  >
  > * Change CategoryCountRequest.filters.service (Added Enum)

* POST/resource/inventory/\{tenant\_id}/resource\_listing Get Resource Listing

  > 📘 Parameter
  >
  > * Change ResourceListingRequest.cloud (Added Enum)

* POST/resource/inventory/\{tenant\_id}/resources Get Inventory Details

  > 📘 Parameter
  >
  > * Change InventoryResourceDetailsRequest.filters.service (Added Enum)

* POST/resource/tags/\{tenant\_id}/remediation Create Resource Tag Remediation

  > 📘 Parameter
  >
  > * Change CreateRemediationRequest.cloud (Added Enum)

* POST/security/executive\_dashboard/threats/by\_cloud\_accounts Get Threat by Cloud Accounts

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

  > 📘 Return Type
  >
  > * Change summary\_by\_accounts.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/threats/by\_region Get Threat by Region

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

  > 📘 Return Type
  >
  > * Change summary\_by\_cloudprovider.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/threats/by\_resource\_category Get Threat by Resource Category

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

* POST/security/executive\_dashboard/threats/trend\_by\_severity Get Threats by Trend

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

* POST/security/executive\_dashboard/violations/by\_cloud\_account Get Config Violation by Cloud Account

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

  > 📘 Return Type
  >
  > * Change summary\_by\_accounts.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/violations/by\_region Get Config Violation By Region

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

  > 📘 Return Type
  >
  > * Change summary\_by\_cloudprovider.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/violations/by\_resource\_category Get Config Violation by Resource Category

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

* POST/security/executive\_dashboard/violations/trend\_by\_severity Get Config Violation trend by severity

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

* POST/security/executive\_dashboard/vulnerabilities/by\_cloud\_account Get Vulnerability by Cloud Account

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

  > 📘 Return Type
  >
  > * Change summary\_by\_accounts.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/vulnerabilities/by\_region Get Vulnerability by Region

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

  > 📘 Return Type
  >
  > * Change summary\_by\_cloudprovider.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/vulnerabilities/trend\_by\_severity Get Vulnerability by Trend

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

* GET/usergroups/view/\{group\_id} Describe UserGroup

  > 📘 Return Type
  >
  > * Change updated\_at
  > * Change total\_roles
  > * Change total\_users

* GET/users/filter-options List Users

  > 📘 Return Type
  >
  > * Add tenants.integrated\_tool\_providers
  > * Add tenants.cloud\_providers.cloud\_accounts.status//Status of Account
  > * Add tenants.cloud\_providers.cloud\_accounts.scope//Scope of the account
  > * Change tenants.cloud\_providers.cloud (Added Enum)
  > * Change tenants.cloud\_providers.cloud\_accounts.cloud\_account\_id
  > * Change tenants.cloud\_providers.cloud\_accounts.cloud\_account\_name

* GET/users/list List Users

  > 📘 Return Type
  >
  > * Add users.source\_user\_id//source user id

* GET/users/product-bundles List Product Bundles and Role Types

  > 📘 Return Type
  >
  > * Add bundle\_id
  > * Add bundle\_code//Product bundle code
  > * Change bundle\_name
  > * Change bundle\_description
  > * Change role\_types

* GET/users/view/\{user\_id} Describe User

  > 📘 Return Type
  >
  > * Add source\_user\_id//source user id

* POST/v1/auth/tokens/refresh Get Refresh Token

  > 📘 Return Type
  >
  > * Change refresh\_count (Data Type)

* POST/v1/cost/costoptimizer/optimizerate/long\_term\_savings/recommended\_reservations/savings\_summary Saving Summary for Recommended Reservations

  > 📘 Parameter
  >
  > * Change RecommendedReservationsSavingsSummaryRequest.services

* POST/v1/cost/tags/list Returns a list of CostTag ids

  > 📘 Parameter
  >
  > * Change CostTagListRequest.filters.clouds

* GET/v1/executive\_dashboard/all Get all Dashboard Definitions

  > 📘 Return Type
  >
  > * Change sysId
  > * Change lastUpdate
  > * Change table

* POST/v1/executive\_dashboard/batch Get Dashboard Definitions

  > 📘 Parameter
  >
  > * Change RecordIdentityBatchRequest.ids.sysId
  > * Change RecordIdentityBatchRequest.ids.lastUpdate
  > * Change RecordIdentityBatchRequest.ids.table

  > 📘 Return Type
  >
  > * Change user.sysId
  > * Change user.lastUpdate
  > * Change user.table
  > * Change headVersion.sysId
  > * Change headVersion.lastUpdate
  > * Change headVersion.table
  > * Change releaseVersion.sysId
  > * Change releaseVersion.lastUpdate
  > * Change releaseVersion.table

* POST/v1/executive\_dashboard/create Create new Dashboard Definition

  > 📘 Return Type
  >
  > * Change user.sysId
  > * Change user.lastUpdate
  > * Change user.table
  > * Change headVersion.sysId
  > * Change headVersion.lastUpdate
  > * Change headVersion.table
  > * Change releaseVersion.sysId
  > * Change releaseVersion.lastUpdate
  > * Change releaseVersion.table

* GET/v1/executive\_dashboard/item/\{dashboard\_id} Get Dashboard Definition

  > 📘 Return Type
  >
  > * Change user.sysId
  > * Change user.lastUpdate
  > * Change user.table
  > * Change headVersion.sysId
  > * Change headVersion.lastUpdate
  > * Change headVersion.table
  > * Change releaseVersion.sysId
  > * Change releaseVersion.lastUpdate
  > * Change releaseVersion.table

* GET/v1/executive\_dashboard/item/\{dashboard\_id}/history Get the history of a Dashboard Definition

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* GET/v1/executive\_dashboard/portals/resolve Resolve a portal path to its Dashboard Definition version

  > 📘 Return Type
  >
  > * Change sysId
  > * Change lastUpdate
  > * Change table

* POST/v1/executive\_dashboard\_version/batch Get Dashboard Versions

  > 📘 Parameter
  >
  > * Change RecordIdentityBatchRequest.ids.sysId
  > * Change RecordIdentityBatchRequest.ids.lastUpdate
  > * Change RecordIdentityBatchRequest.ids.table

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* POST/v1/executive\_dashboard\_version/create Create new Dashboard Definition Version

  > 📘 Parameter
  >
  > * Change DashboardDefinitionVersion.definition.sysId
  > * Change DashboardDefinitionVersion.definition.lastUpdate
  > * Change DashboardDefinitionVersion.definition.table
  > * Change DashboardDefinitionVersion.predecessor.sysId
  > * Change DashboardDefinitionVersion.predecessor.lastUpdate
  > * Change DashboardDefinitionVersion.predecessor.table

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* GET/v1/executive\_dashboard\_version/item/\{version\_id} Get Dashboard Definition Version

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* GET/v1/executive\_dashboard\_version/item/\{version\_id}/make-head Make Dashboard Definition Version the Head version

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* GET/v1/executive\_dashboard\_version/item/\{version\_id}/make-release Make Dashboard Definition Version the Release version

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* GET/v1/tag\_baseline/all Get all Tag Baseline Definitions

  > 📘 Return Type
  >
  > * Change sysId
  > * Change lastUpdate
  > * Change table

* POST/v1/tag\_baseline/batch Get Baselines

  > 📘 Parameter
  >
  > * Change RecordIdentityBatchRequest.ids.sysId
  > * Change RecordIdentityBatchRequest.ids.lastUpdate
  > * Change RecordIdentityBatchRequest.ids.table

  > 📘 Return Type
  >
  > * Change headVersion.sysId
  > * Change headVersion.lastUpdate
  > * Change headVersion.table
  > * Change releaseVersion.sysId
  > * Change releaseVersion.lastUpdate
  > * Change releaseVersion.table

* POST/v1/tag\_baseline/create Create new Tag Baseline

  > 📘 Return Type
  >
  > * Change headVersion.sysId
  > * Change headVersion.lastUpdate
  > * Change headVersion.table
  > * Change releaseVersion.sysId
  > * Change releaseVersion.lastUpdate
  > * Change releaseVersion.table

* GET/v1/tag\_baseline/item/\{baseline\_id} Get Tag Baseline Definition

  > 📘 Return Type
  >
  > * Change headVersion.sysId
  > * Change headVersion.lastUpdate
  > * Change headVersion.table
  > * Change releaseVersion.sysId
  > * Change releaseVersion.lastUpdate
  > * Change releaseVersion.table

* GET/v1/tag\_baseline/item/\{baseline\_id}/history Get the history of a Tag Baseline Definition

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* GET/v1/tag\_baseline/item/\{baseline\_id}/set-state Set state of Tag Baseline Definition

  > 📘 Return Type
  >
  > * Change headVersion.sysId
  > * Change headVersion.lastUpdate
  > * Change headVersion.table
  > * Change releaseVersion.sysId
  > * Change releaseVersion.lastUpdate
  > * Change releaseVersion.table

* POST/v1/tag\_baseline\_version/batch Get Dashboard Versions

  > 📘 Parameter
  >
  > * Change RecordIdentityBatchRequest.ids.sysId
  > * Change RecordIdentityBatchRequest.ids.lastUpdate
  > * Change RecordIdentityBatchRequest.ids.table

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* POST/v1/tag\_baseline\_version/create Create new Tag Baseline Definition Version

  > 📘 Parameter
  >
  > * Change TagBaselineDefinitionVersion.definition.sysId
  > * Change TagBaselineDefinitionVersion.definition.lastUpdate
  > * Change TagBaselineDefinitionVersion.definition.table
  > * Change TagBaselineDefinitionVersion.predecessor.sysId
  > * Change TagBaselineDefinitionVersion.predecessor.lastUpdate
  > * Change TagBaselineDefinitionVersion.predecessor.table

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* GET/v1/tag\_baseline\_version/item/\{version\_id} Get Tag Baseline Definition Version

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* GET/v1/tag\_baseline\_version/item/\{version\_id}/make-head Make Tag Baseline Definition Version the Head version

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* GET/v1/tag\_baseline\_version/item/\{version\_id}/make-release Make Tag Baseline Definition Version the Release version

  > 📘 Return Type
  >
  > * Change definition.sysId
  > * Change definition.lastUpdate
  > * Change definition.table
  > * Change predecessor.sysId
  > * Change predecessor.lastUpdate
  > * Change predecessor.table

* POST/v1/tag\_baselines/available\_tags/list Returns a list of AvailableTags ids

  > 📘 Parameter
  >
  > * Change TagBaselineAvailableTagListRequest.filters.filters.clouds

* POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/cloud\_account/list Returns a list of TagPostureCloudAccountSummary identifiers based on input filters

  > 📘 Parameter
  >
  > * Change TagPostureSummaryListRequest.filters.filter.clouds

* POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/resource/list Returns a list of TagPostureResourceSummary identifiers based on input filters

  > 📘 Parameter
  >
  > * Change TagPostureSummaryListRequest.filters.filter.clouds

* GET/v1/user\_details Get User session and roles details

  > 📘 Return Type
  >
  > * Add user.master\_account\_ids//list of master account ids

* POST/v2/security/executive\_dashboard/access/by\_cloud\_account Get Access Violation by Cloud Account

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

  > 📘 Return Type
  >
  > * Change cloud\_provider (Added Enum)

* POST/v2/security/executive\_dashboard/access/by\_region Get Access Violation By Region

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

  > 📘 Return Type
  >
  > * Change cloud\_provider (Added Enum)

* POST/v2/security/executive\_dashboard/access/trend\_by\_severity Get Access Violation trend by severity

  > 📘 Parameter
  >
  > * Change SecurityDashboardRequest.filter.tenants
  > * Change SecurityDashboardRequest.filter.clouds
  > * Change SecurityDashboardRequest.filter.cloud\_accounts

* PUT/cost/posture/account\_or\_tenant/visibility/cloud\_usage\_summary List Visibility Summary by Cloud Account Usage
  > 📘 Parameter
  >
  > * Change ListIdentifierWiseRequest.date\_filter

* PUT/cost/posture/account\_or\_tenant/visibility/identifier\_wise\_cost List Visibility Summary by Identifier
  > 📘 Parameter
  >
  > * Change ListIdentifierWiseRequest.date\_filter

* POST/cost/posture/dashboard\_summary List Dashboard Summary by Account, Tenant, Service type
  > 📘 Parameter
  >
  > * Change CostDashboardSummaryRequest.date\_filter

* PUT/cost/posture/service\_type List Dashboard Summary by Cloud
  > 📘 Parameter
  >
  > * Change CostSummaryDataReqServiceType.date\_filter

* GET/users/list List Users
  > 📘 Parameter
  >
  > * Add master\_account\_id//Specify the master account id
