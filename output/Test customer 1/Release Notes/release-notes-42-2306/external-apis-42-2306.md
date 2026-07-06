---
title: External APIs 4.2 (2306)
excerpt: Released November 22, 2023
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

* PUT/governance/account/\{tenant\_id}/cloud\_account/\{cloud\_account\_id}/update\_policy\_engine Updating Policy Engine
* PUT/v1/background\_job\_handler/configuration Update the configuration of a Background Job Handler
* POST/v1/background\_job\_handler/configuration Fetch the configuration of a Background Job Handler
* POST/v1/background\_job\_handler/list Lists the active Background Job Handlers
* GET/v1/custom\_tags/cloud\_account/\{cloud\_account\_id} List CustomTags by Cloud Account
* POST/v1/custom\_tags/cloud\_account/\{cloud\_account\_id} Set CustomTags by Cloud Account
* DELETE/v1/custom\_tags/cloud\_account/\{cloud\_account\_id} Delete CustomTags by Cloud Account
* GET/v1/custom\_tags/master\_account/\{master\_account\_id} List CustomTags by Master Account
* POST/v1/custom\_tags/master\_account/\{master\_account\_id} Set CustomTags by Master Account
* DELETE/v1/custom\_tags/master\_account/\{master\_account\_id} Delete CustomTags by Master Account
* GET/v1/custom\_tags/tenant/\{tenant\_id} List CustomTags by Tenant
* POST/v1/custom\_tags/tenant/\{tenant\_id} Set CustomTags by Tenant
* DELETE/v1/custom\_tags/tenant/\{tenant\_id} Delete CustomTags by Tenant
* POST/v1/runbook/\{tenant\_id}/AWS/automation/\{document\_id} Execute automation document
* POST/v1/runbook/\{tenant\_id}/AWS/command/\{document\_id} Execute command document
* DELETE/v1/runbook/\{tenant\_id}/AWS/command/\{execution\_id} Cancel command execution
* POST/v1/runbook/\{tenant\_id}/AWS/documents/sync Manual document sync
* GET/v1/runbook/\{tenant\_id}/AWS/execution/instance/list/\{execution\_id} List execution instances
* GET/v1/security/notification/\{cloud\_account\_id}/\{sub\_category} Get Security Notification Configuration
* POST/v1/security/notification/\{cloud\_account\_id}/\{sub\_category} Update Security Notification Configuration
* DELETE/v1/waf-frameworks/\{tenant\_id}/best\_practice/delete Framework Question Delete
* DELETE/v1/waf-frameworks/\{tenant\_id}/pillar/delete Framework Pillar Delete
* DELETE/v1/waf-frameworks/\{tenant\_id}/question/delete Framework Question Delete
* POST/v2/audit/auditlog/batch Audit Detail
* POST/v2/audit/auditlog/list Audit List
* PUT/v2/reports/pin/\{report\_id} Create pinned report
* GET/v2/reports/pinned/list List pinned report
* PUT/v2/reports/unpin/\{report\_id} Delete pinned report
* POST/v2/reports/user\_view/create Create view of the report
* POST/v2/reports/user\_view/delete Delete view of the report
* GET/v2/reports/user\_view/list List of user report views
* POST/v2/reports/user\_view/update Update view of the report

## What's Deprecated

Following APIs will be deprecated in 2307:

* POST /resource/tags/\{tenant\_id}/tag\_config\_rule 
* DELETE /resource/tags/\{tenant\_id}/tag\_config\_rule 
* GET /resource/tags/\{tenant\_id}/list\_tag\_config\_rules 
* POST /resource/tags/get\_tag\_keys 
* POST /resource/tags/\{tenant\_id}/get\_tenant\_resources
* POST /operations/anomaly\_detector/activity\_insights/\{tenant\_id}/list
* GET /operations/anomaly\_detector/activity\_insights/\{tenant\_id}/list\_category
* GET /operations/anomaly\_detector/activity\_insights/\{tenant\_id}/list\_user
* POST /operations/anomaly\_detector/metric\_anomalies/\{tenant\_id}/list
* GET /operations/anomaly\_detector/metric\_anomalies/\{tenant\_id}/list\_category
* GET /operations/anomaly\_detector/metric\_anomalies/\{tenant\_id}/list\_cloud\_account
* GET /operations/anomaly\_detector/recommendations/\{tenant\_id}/list
* POST /operations/anomaly\_detector/recommendations/\{tenant\_id}/list\_impacted\_resources
* GET /operations/anomaly\_detector/recommendations/\{tenant\_id}/resolve
* /compliance/\{tenant\_id}/compliance\_standards/\{cloud\_account\_id}/get\_configurations

## What's Changed

* POST/budget/create Create Budget
  > 📘 Parameter
  >
  > * Change BudgetCreateUpdateReqModel.status
  > * Change BudgetCreateUpdateReqModel.budget\_event\_type

* PUT/budget/update Update Budget
  > 📘 Parameter
  >
  > * Change BudgetCreateUpdateReqModel.status
  > * Change BudgetCreateUpdateReqModel.budget\_event\_type

* POST/governance/account/\{tenant\_id}/cloud\_account/\{cloud\_account\_id}/config\_validation Config Validation Details

  > 📘 Parameter
  >
  > * Change ConfigValidationRequest.policy\_engine
  > * Change ConfigValidationRequest.service\_name

  > 📘 Return Type
  >
  > * Add config\_validations//Config validation results
  > * Delete~~config\_validation~~//config validation either null or \{}
  > * Change status
  > * Change mandatory\_requirements
  > * Change optional\_requirements

* POST/governance/account/\{tenant\_id}/create/cloud\_accounts On-board Cloud Accounts

  > 📘 Parameter
  >
  > * Change CloudAccountCreateRequestModel.scope (Removed Enum)

* PUT/governance/account/\{tenant\_id}/update/\{cloud\_account\_id} Update Cloud Account

  > 📘 Parameter
  >
  > * Change CloudAccountUpdateRequestModel.scope (Removed Enum)

* PUT/governance/account/\{tenant\_id}/update/\{parent\_account\_id}/onboard\_csp\_subscription On-Boarding CSP Subscription
  > 📘 Parameter
  >
  > * Change CSPOnboardSubscriptionRequestModel.scope (Removed Enum)

* POST/governance/guardrails/policies/\{tenant\_id}/create Create Policy Schedules

  > 📘 Parameter
  >
  > * Add UpdateScheduleRequest.recurrence//Recurrence of the schedule

* PUT/governance/guardrails/policies/\{tenant\_id}/update/\{schedule\_id} Update Policy Schedules

  > 📘 Parameter
  >
  > * Add UpdateScheduleRequest.recurrence//Recurrence of the schedule

* POST/operations/automation/scripts/\{tenant\_id}/create Create Script Schedules

  > 📘 Parameter
  >
  > * Add UpdateScheduleRequestScript.recurrence//Recurrence of the schedule

* PUT/operations/automation/scripts/\{tenant\_id}/update/\{schedule\_id} Update Script Schedules

  > 📘 Parameter
  >
  > * Add UpdateScheduleRequestScript.recurrence//Recurrence of the schedule

* POST/operations/automation/templates/\{tenant\_id}/create Create Template Schedules

  > 📘 Parameter
  >
  > * Add UpdateScheduleRequest.recurrence//Recurrence of the schedule

* PUT/operations/automation/templates/\{tenant\_id}/update/\{schedule\_id} Update Template Schedules

  > 📘 Parameter
  >
  > * Add UpdateScheduleRequest.recurrence//Recurrence of the schedule

* PUT/tenants/\{tenant\_id} Update Tenant

  > 📘 Parameter
  >
  > * Change UpdateTenantRequest.account\_id

* POST/v1/integrations/servicenow/cmdb\_sync/trigger Trigger CMDB sync

  > 📘 Parameter
  >
  > * Add ServiceNowCmdbSyncRequest.update\_configuration\_for\_existing\_records//Configuration update flag

* GET/v1/master\_accounts/item/\{master\_account\_id} Master Account View

  > 📘 Return Type
  >
  > * Change custom\_tags

* POST/v1/runbook/\{tenant\_id}/AWS/documents/execution/list List executions

  > 📘 Parameter
  >
  > * Add AwsSsmListDocumentExecutionRequest.filters.query\_filter

* POST/v1/runbook/\{tenant\_id}/AWS/documents/list List Documents

  > 📘 Parameter
  >
  > * Add AwsSsmListDocumentsRequest.filters.query\_filter

* POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/cloud\_account/list Returns a list of TagPostureCloudAccountSummary identifiers based on input filters

  > 📘 Parameter
  >
  > * Change TagPostureSummaryListRequest.sort.column (Added Enum)

* POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/resource/list Returns a list of TagPostureResourceSummary identifiers based on input filters

  > 📘 Parameter
  >
  > * Change TagPostureSummaryListRequest.sort.column (Added Enum)

* GET/v1/user\_details Get User session and roles details

  > 📘 Return Type
  >
  > * Add tenants.is\_default//If user created under particular tenant it will be set to True or else False

* POST/v1/well-architected-framework/assessment-definition/batch Get Dashboard Versions

  > 📘 Return Type
  >
  > * Add notification\_configuration

* POST/v1/well-architected-framework/assessment-definition/create Create new Assessment

  > 📘 Return Type
  >
  > * Add notification\_configuration

* GET/v1/well-architected-framework/assessment-definition/item/\{assessment\_id} Get Assessment Definition

  > 📘 Return Type
  >
  > * Add notification\_configuration

* POST/v1/well-architected-framework/assessment-definition/item/\{assessment\_id}/set-state Set state of Assessment Definition

  > 📘 Parameter
  >
  > * Add WellArchitectedFrameworkAssessmentDefinition.notification\_configuration

  > 📘 Return Type
  >
  > * Add notification\_configuration

* POST/v1/well-architected-framework/assessment-definition/list Filter Assessment Definitions

  > 📘 Parameter
  >
  > * Add AssessmentDefinitionListRequest.sort//Sort criteria
  > * Add AssessmentDefinitionListRequest.filters.query

* POST/v1/well-architected-framework/assessment-run-report/create Schedule the generation of a report for an assessment run

  > 📘 Parameter
  >
  > * Add WellArchitectedFrameworkReportCreateRequest.assessment\_run\_history//ID of the assessment run history
  > * Add WellArchitectedFrameworkReportCreateRequest.report\_type//Type of Well Architected report
  > * Delete~~WellArchitectedFrameworkReportCreateRequest.assessment\_run\_history\_id~~//ID of the assessment run history

* POST/v1/well-architected-framework/assessment-run-report/item/\{report\_id} Fetch an assessment run report by ID

  > 📘 Return Type
  >
  > * Add framework\_id//Identity of the Framework

* POST/v1/well-architected-framework/\{tenant\_id}/best-practice/batch Batch Best Practices

  > 📘 Return Type
  >
  > * Change risk

* POST/v1/well-architected-framework/\{tenant\_id}/best-practice/create Best practices Create

  > 📘 Parameter
  >
  > * Change WellArchitectedFrameworkBestPracticeRequest.best\_practices.risk

* POST/v1/well-architected-framework/\{tenant\_id}/best-practice/update Best practice Update

  > 📘 Parameter
  >
  > * Change WellArchitectedFrameworkBestPractice.risk

  > 📘 Return Type
  >
  > * Change risk

* GET/v1/workload-definition/item/\{workload\_id}/history Get the history of a Workload Definition

  > 📘 Return Type
  >
  > * Delete~~details.tags.key~~//Key of the workload tag
  > * Delete~~details.tags.value~~//Value of the workload tag

* POST/v1/workload-definition/list Filter Workload Definitions

  > 📘 Parameter
  >
  > * Add WorkloadDefinitionListRequest.sort//Sort criteria
  > * Add WorkloadDefinitionListRequest.filters.query

* GET/v1/workload-query/resource/filters/service-resource Returns list of WorkloadServiceResource with all possible filter values

  > 📘 Return Type
  >
  > * Add supports\_tags//Whether resource has tag support

* POST/v1/workload-version/batch Get Workload Versions

  > 📘 Return Type
  >
  > * Delete~~details.tags.key~~//Key of the workload tag
  > * Delete~~details.tags.value~~//Value of the workload tag

* POST/v1/workload-version/create Create new Workload Definition Version

  > 📘 Parameter
  >
  > * Delete~~WorkloadDefinitionVersion.details.tags.key~~//Key of the workload tag
  > * Delete~~WorkloadDefinitionVersion.details.tags.value~~//Value of the workload tag

  > 📘 Return Type
  >
  > * Delete~~details.tags.key~~//Key of the workload tag
  > * Delete~~details.tags.value~~//Value of the workload tag

* GET/v1/workload-version/item/\{version\_id} Get Workload Definition Version

  > 📘 Return Type
  >
  > * Delete~~details.tags.key~~//Key of the workload tag
  > * Delete~~details.tags.value~~//Value of the workload tag

* GET/v1/workload-version/item/\{version\_id}/make-head Make Workload Definition Version the Head version

  > 📘 Return Type
  >
  > * Delete~~details.tags.key~~//Key of the workload tag
  > * Delete~~details.tags.value~~//Value of the workload tag

* GET/v1/workload-version/item/\{version\_id}/make-release Make Workload Definition Version the Release version

  > 📘 Return Type
  >
  > * Delete~~details.tags.key~~//Key of the workload tag
  > * Delete~~details.tags.value~~//Value of the workload tag

* POST/v1/workload-version/parseImport Parse Workload Definition Version

  > 📘 Return Type
  >
  > * Delete~~tags.key~~//Key of the workload tag
  > * Delete~~tags.value~~//Value of the workload tag
