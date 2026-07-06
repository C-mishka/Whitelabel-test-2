---
title: External APIs 4.3 (2401) - What's Changed Part-III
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

* POST/users/forget\_password/\{user\_id} Forget Password

> 📘 Return Type
>
> * Delete~~status~~//Status of forget password API call.
> * Delete~~message~~//Message of forget password API call. message.

* GET/users/profile/\{user\_id} View User Profile

> 📘 Return Type
>
> * Delete~~message~~//Message of profile API call

* POST/users/\{user\_id}/activate\_user/\{auth\_token} Activate User

> 📘 Parameter
>
> * Add ActivateRequest
> * Delete~~ActivateRequestModel~~

* POST/v1/auth/tokens/refresh Get Refresh Token

> 📘 Parameter
>
> * Add RefreshTokenRequest
> * Delete~~RefreshTokenRequestModel~~

* POST/v1/aws-security-hub/dashboard/findings/list Returns a list AWS Security Hub Findings ids

> 📘 Parameter
>
> * Change AwsSecurityHubFindingListRequest.filters.filters.clouds

* POST/v1/cost/costoptimizer/optimizerate/long\_term\_savings/recommended\_reservations/savings\_summary Saving Summary for Recommended Reservations

> 📘 Parameter
>
> * Change RecommendedReservationsSavingsSummaryRequest.services

* POST/v1/cost/tags/list Returns a list of CostTag ids

> 📘 Parameter
>
> * Change CostTagListRequest.filters.clouds

* POST/v1/integrations/servicenow/cmdb\_config/list\_inventory\_attributes List Inventory Attributes for Resource

> 📘 Parameter
>
> * Change ServiceNowCmdbViewInventorySchemaRequest.service\_name (Added Enum)

* POST/v1/integrations/servicenow/cmdb\_config/view\_hierarchy View Cloud Schema Hierarchy

> 📘 Parameter
>
> * Add ServiceNowCmdbCloudSchemaRequest.monitoring\_support\_schema//flag to return inventory hierarchy for monitoring support resources
> * Change ServiceNowCmdbCloudSchemaRequest.service\_name (Added Enum)

* POST/v1/master\_accounts

> 📘 Parameter
>
> * Add CreateMasterAccountRequest.products//Products to enable
> * Delete~~CreateMasterAccountRequest.is\_full\_access~~
> * Delete~~CreateMasterAccountRequest.product\_bundles~~//Product Bundle List
> * Delete~~CreateMasterAccountRequest.cost\_settings~~//Discount config info
> * Delete~~CreateMasterAccountRequest.supported\_bundles~~//Supported Bundle List

* DELETE/v1/master\_accounts/item/\{master\_account\_id} Master Account Delete

> 📘 Return Type
>
> * Delete~~message~~//Response message.

* GET/v1/master\_accounts/item/\{master\_account\_id} Master Account View

> 📘 Return Type
>
> * Add products//Products enabled in the master account
> * Delete~~is\_full\_access//Whether full access or not.~~
> * Delete~~cost\_settings~~//Discount config info
> * Delete~~metadata~~//Additional metadata information of master account

* POST/v1/tag\_baseline/batch Get Baselines

> 📘 Return Type
>
> * Add title//Name of the baseline
> * Add description//Description of the baseline
> * Add scope//At what scope level the baseline should work

* POST/v1/tag\_baseline/create Create new Tag Baseline

> 📘 Return Type
>
> * Add title//Name of the baseline
> * Add description//Description of the baseline
> * Add scope//At what scope level the baseline should work

* GET/v1/tag\_baseline/item/\{baseline\_id} Get Tag Baseline Definition

> 📘 Return Type
>
> * Add title//Name of the baseline
> * Add description//Description of the baseline
> * Add scope//At what scope level the baseline should work

* GET/v1/tag\_baseline/item/\{baseline\_id}/history Get the history of a Tag Baseline Definition

> 📘 Return Type
>
> * Delete~~details.title~~//Name of the baseline
> * Delete~~details.description~~//Description of the baseline
> * Delete~~details.scope~~//At what scope level the baseline should work

* POST/v1/tag\_baseline\_version/batch Get Dashboard Versions

> 📘 Return Type
>
> * Delete~~details.title~~//Name of the baseline
> * Delete~~details.description~~//Description of the baseline
> * Delete~~details.scope~~//At what scope level the baseline should work

* POST/v1/tag\_baseline\_version/create Create new Tag Baseline Definition Version

> 📘 Parameter
>
> * Delete~~TagBaselineDefinitionVersion.details.title~~//Name of the baseline
> * Delete~~TagBaselineDefinitionVersion.details.description~~//Description of the baseline
> * Delete~~TagBaselineDefinitionVersion.details.scope~~//At what scope level the baseline should work

> 📘 Return Type
>
> * Delete~~details.title~~//Name of the baseline
> * Delete~~details.description~~//Description of the baseline
> * Delete~~details.scope~~//At what scope level the baseline should work

* GET/v1/tag\_baseline\_version/item/\{version\_id} Get Tag Baseline Definition Version

> 📘 Return Type
>
> * Delete~~details.title~~//Name of the baseline
> * Delete~~details.description~~//Description of the baseline
> * Delete~~details.scope~~//At what scope level the baseline should work

* GET/v1/tag\_baseline\_version/item/\{version\_id}/make-head Make Tag Baseline Definition Version the Head version

> 📘 Return Type
>
> * Delete~~details.title~~//Name of the baseline
> * Delete~~details.description~~//Description of the baseline
> * Delete~~details.scope~~//At what scope level the baseline should work

* GET/v1/tag\_baseline\_version/item/\{version\_id}/make-release Make Tag Baseline Definition Version the Release version

> 📘 Return Type
>
> * Delete~~details.title~~//Name of the baseline
> * Delete~~details.description~~//Description of the baseline
> * Delete~~details.scope~~//At what scope level the baseline should work

* POST/v1/tag\_baseline\_version/parseImport Parse Tag Baseline Definition Version

> 📘 Return Type
>
> * Delete~~title~~//Name of the baseline
> * Delete~~description~~//Description of the baseline
> * Delete~~scope~~//At what scope level the baseline should work

* POST/v1/tag\_baselines/available\_tags/batch Returns a batch of AvailableTag

> 📘 Parameter
>
> * Add TagBaselineAvailableTagBatchRequest
> * Delete~~BatchRequest~~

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

* GET/v1/user/switch\_account/\{master\_account\_id} Switch Master Account

> 📘 Return Type
>
> * Add auth\_type//Authentication type.
> * Add require\_access\_key//Whether access key required.
> * Add workflow//Workflow details
> * Add auth\_method//Authentication method.
> * Add cost\_unit//Constant unit.
> * Add is\_full\_access//Whether full access or not.
> * Add subscription\_details//Subscription details.
> * Add dashboard\_reference//Dashboard reference.
> * Add payment//Payment list.
> * Add is\_product\_admin//Whether Product admin or not.
> * Add cost\_currency//Cost currency.
> * Add footer\_text//Footer text.
> * Delete~~license\_expiry~~//License Expiry
> * Change account\_id
> * Change is\_account\_admin
> * Change alias
> * Change audit

* DELETE/v1/user\_delegation/master\_accounts/\{master\_account\_id}/rules/item/\{rule\_id} Delete User Delegation

> 📘 Return Type
>
> * Delete~~message~~//Response message.

* GET/v1/user\_details Get User session and roles details

> 📘 Return Type
>
> * Delete~~supported\_pillars~~//Supported pillars.

* POST/v1/user\_preferences/\{user\_id}/value/get Get details of the user preference

> 📘 Return Type
>
> * Add updated\_at//When the user preference was updated
> * Delete~~update\_at~~//When the user preference was updated

* POST/v1/user\_preferences/\{user\_id}/value/list List all user preferences

> 📘 Return Type
>
> * Add names//Map from name to last update timestamp

* POST/v1/user\_preferences/\{user\_id}/value/set Create a new user preference

> 📘 Parameter
>
> * Add UserPreference.updated\_at//When the user preference was updated
> * Delete~~UserPreference.update\_at~~//When the user preference was updated

> 📘 Return Type
>
> * Add updated\_at//When the user preference was updated
> * Delete~~update\_at~~//When the user preference was updated

* GET/v1/well-architected-framework/assessment-definition/item/\{assessment\_id}/history Get the history of an Assessment Definition

> 📘 Return Type
>
> * Delete~~details.sync\_with\_hyperscaler.AWS.cloud\_account\_id~~//ID of cloud account
> * Delete~~details.sync\_with\_hyperscaler.AWS.region~~//Name of region

* POST/v1/well-architected-framework/assessment-definition/list Filter Assessment Definitions

> 📘 Parameter
>
> * Change AssessmentDefinitionListRequest.sort.column (Added Enum)

* POST/v1/well-architected-framework/assessment-run-report/create Schedule the generation of a report for an assessment run

> 📘 Parameter
>
> * Change WellArchitectedFrameworkReportCreateRequest.report\_type (Added Enum)

* POST/v1/well-architected-framework/assessment-version/batch Get Assessment Versions

> 📘 Return Type
>
> * Delete~~details.sync\_with\_hyperscaler.AWS.cloud\_account\_id~~//ID of cloud account
> * Delete~~details.sync\_with\_hyperscaler.AWS.region~~//Name of region

* POST/v1/well-architected-framework/assessment-version/create Create new Assessment Definition Version

> 📘 Parameter
>
> * Delete~~WellArchitectedFrameworkAssessmentDefinitionVersion.details.sync\_with\_hyperscaler.AWS.cloud\_account\_id~~//ID of cloud account
> * Delete~~WellArchitectedFrameworkAssessmentDefinitionVersion.details.sync\_with\_hyperscaler.AWS.region~~//Name of region

> 📘 Return Type
>
> * Delete~~details.sync\_with\_hyperscaler.AWS.cloud\_account\_id~~//ID of cloud account
> * Delete~~details.sync\_with\_hyperscaler.AWS.region~~//Name of region

* GET/v1/well-architected-framework/assessment-version/item/\{version\_id} Get Assessment Definition Version

> 📘 Return Type
>
> * Delete~~details.sync\_with\_hyperscaler.AWS.cloud\_account\_id~~//ID of cloud account
> * Delete~~details.sync\_with\_hyperscaler.AWS.region~~//Name of region

* GET/v1/well-architected-framework/assessment-version/item/\{version\_id}/make-head Make Assessment Definition Version the Head version

> 📘 Return Type
>
> * Delete~~details.sync\_with\_hyperscaler.AWS.cloud\_account\_id~~//ID of cloud account
> * Delete~~details.sync\_with\_hyperscaler.AWS.region~~//Name of region

* GET/v1/well-architected-framework/assessment-version/item/\{version\_id}/make-release Make Assessment Definition Version the Release version

> 📘 Return Type
>
> * Delete~~details.sync\_with\_hyperscaler.AWS.cloud\_account\_id~~//ID of cloud account
> * Delete~~details.sync\_with\_hyperscaler.AWS.region~~//Name of region

* GET/v1/well-architected-framework/assessment-version/item/\{version\_id}/set-state Set state of Assessment Definition Version

> 📘 Return Type
>
> * Delete~~details.sync\_with\_hyperscaler.AWS.cloud\_account\_id~~//ID of cloud account
> * Delete~~details.sync\_with\_hyperscaler.AWS.region~~//Name of region

* POST/v1/well-architected-framework/assessment-version/parseImport Parse Assessment Definition Version

> 📘 Return Type
>
> * Delete~~sync\_with\_hyperscaler.AWS.cloud\_account\_id~~//ID of cloud account
> * Delete~~sync\_with\_hyperscaler.AWS.region~~//Name of region

* POST/v1/well-architected-framework/\{tenant\_id}/framework/batch Batch Frameworks

> 📘 Return Type
>
> * Change valid\_service\_types

* POST/v1/well-architected-framework/\{tenant\_id}/framework/create Framework Create

> 📘 Parameter
>
> * Change WellArchitectedFramework.valid\_service\_types

> 📘 Return Type
>
> * Change valid\_service\_types

* POST/v1/well-architected-framework/\{tenant\_id}/framework/update Framework Update

> 📘 Parameter
>
> * Change WellArchitectedFramework.valid\_service\_types

> 📘 Return Type
>
> * Change valid\_service\_types

* POST/v1/workload-definition/list Filter Workload Definitions

> 📘 Parameter
>
> * Change WorkloadDefinitionListRequest.sort.column (Added Enum)

* GET/v1/workload-query/resource/filters/service-resource Returns list of WorkloadServiceResource with all possible filter values

> 📘 Return Type
>
> * Change cloud (Added Enum)

* POST/v2/audit/auditlog/list Audit List

> 📘 Parameter
>
> * Change AuditLogListRequest.filters.event\_types
> * Change AuditLogListRequest.filters.event\_actions

* POST/v2/security/executive\_dashboard/access/by\_cloud\_account Get Access Violation by Cloud Account

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

> 📘 Return Type
>
> * Change cloud\_provider (Added Enum)

* POST/v2/security/executive\_dashboard/access/by\_region Get Access Violation By Region

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

> 📘 Return Type
>
> * Change cloud\_provider (Added Enum)

* POST/v2/security/executive\_dashboard/access/trend\_by\_severity Get Access Violation trend by severity

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

* PUT/\{tenant\_id}/budgets/threshold\_alerts/update Update Budget Threshold Alerts

> 📘 Parameter
>
> * Add ThresholdAlertUpdateRequest
> * Delete~~ThresholdAlertUpdateReqModel~~

* POST/\{tenant\_id}/budgets/threshold\_alerts/view View Budget Threshold Alerts

> 📘 Parameter
>
> * Add ThresholdAlertViewListRequest
> * Delete~~ThresholdAlertViewListReqModel~~
