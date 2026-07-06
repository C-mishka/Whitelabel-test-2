---
title: External APIs 4.3 (2401) - What's Changed Part-II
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

* GET/governance/guardrails/\{tenant\_id}/recommendations/\{recommendation\_id} Describe Policy Recommendations

> 📘 Return Type
>
> * Delete~~actions.name~~//recommendation action name
> * Delete~~actions.terms\_and\_conditions~~//Terms and conditions for performing the recommended action
> * Delete~~actions.resource\_level~~//if the action will be performed at the resource level
> * Delete~~actions.action\_type~~//Type of action will be always template
> * Delete~~actions.action\_resource\_name~~//Name of template
> * Delete~~actions.description~~//Description about the action in details

* POST/operation/automation/scripts/\{tenant\_id} Create Script

> 📘 Parameter
>
> * Add CreateScriptRequest.script\_info.content//File content, if path type is specified as file
> * Add CreateScriptRequest.dependencies.content//File content, if path type is specified as file
> * Change CreateScriptRequest.scope
> * Change CreateScriptRequest.script\_info.path\_type
> * Change CreateScriptRequest.dependencies.path\_type

* POST/operation/automation/scripts/\{tenant\_id}/scan Scan Script

> 📘 Parameter
>
> * Add ScriptScanRequest.script\_info.content//File content, if path type is specified as file
> * Add ScriptScanRequest.dependencies.content//File content, if path type is specified as file
> * Change ScriptScanRequest.script\_info.path\_type
> * Change ScriptScanRequest.dependencies.path\_type

* GET/operation/automation/template/\{tenant\_id}/get/\{job\_id} View Template Job

> 📘 Return Type
>
> * Add id//Unique ID of the Template Job
> * Add name//Name of the Template Job
> * Add created\_at//Template Job start time in UTC
> * Add terraform\_state//Terraform Template state
> * Add args//Template Job execution template inputs arguments
> * Add output//Template Job outputs
> * Add attachment\_id//Terraform job log ID
> * Add resources
> * Delete~~template\_job\_id~~//Unique ID of the Template Job
> * Delete~~template\_job\_name~~//Name of the Template Job
> * Delete~~started\_at~~//Template Job start time in UTC
> * Change status
> * Change status\_reason
> * Change completed\_at
> * Change execution\_type

* GET/operation/automation/template/\{tenant\_id}/jobs/list List Templates Jobs

> 📘 Return Type
>
> * Add jobs.id//Unique ID of the template job.
> * Delete~~jobs.template\_job\_id~~//Unique ID of the template job.
> * Change jobs.name
> * Change jobs.status
> * Change jobs.type
> * Change jobs.status\_reason
> * Change jobs.username
> * Change jobs.job\_actions

* POST/operation/automation/templates/\{tenant\_id} Create Template

> 📘 Parameter
>
> * Add CreateTemplateRequest
> * Delete~~CreateTemplateReq~~

* DELETE/operation/automation/\{tenant\_id}/scripts/\{script\_id} Delete Script

> 📘 Return Type
>
> * Delete~~message~~//Delete Response message.

* PUT/operation/automation/\{tenant\_id}/scripts/\{script\_id} Update Script

> 📘 Parameter
>
> * Add CreateScriptRequest.script\_info.content//File content, if path type is specified as file
> * Add CreateScriptRequest.dependencies.content//File content, if path type is specified as file
> * Change CreateScriptRequest.scope
> * Change CreateScriptRequest.script\_info.path\_type
> * Change CreateScriptRequest.dependencies.path\_type

* GET/operation/automation/\{tenant\_id}/scripts/\{script\_id} Describe Script

> 📘 Return Type
>
> * Change category

* DELETE/operation/automation/\{tenant\_id}/templates/\{template\_id} Delete Template

> 📘 Return Type
>
> * Delete~~message~~//Delete Template Response message.

* PUT/operation/automation/\{tenant\_id}/templates/\{template\_id} Update Template

> 📘 Parameter
>
> * Add CreateTemplateRequest
> * Delete~~CreateTemplateReq~~

> 📘 Return Type
>
> * Delete~~message~~//Response Message on template update

* GET/operation/automation/\{tenant\_id}/templates/\{template\_id} Describe Template

> 📘 Return Type
>
> * Change updated\_at

* POST/operation/automation/\{tenant\_id}/templates/\{template\_id}/execute Execute Template

> 📘 Parameter
>
> * Add TemplateExecuteRequest
> * Delete~~TemplateExecuteReqModel~~

* POST/operation/automation/\{tenant\_id}/templates/\{template\_id}/get\_params Get Template Params

> 📘 Parameter
>
> * Add TemplateGetParamsRequest
> * Delete~~TemplateGetParamsReqModel~~

* POST/operation/automation/\{tenant\_id}/templates/\{template\_id}/validate Validate Template

> 📘 Parameter
>
> * Add TemplateValidateRequest
> * Delete~~TemplateValidateReqModel~~

* POST/operation/posture/dashboard\_summary List Operation Posture Details For Mobile Site

> 📘 Parameter
>
> * Change OperationPostureRequest.service\_name (Added Enum)

* GET/operation/\{tenant\_id}/visibility/\{cloud}/list List Operation Visibility Details

> 📘 Return Type
>
> * Delete~~resource\_list\_data.environment~~//environment

* POST/operations/activity/\{tenant\_id}/create Create New Activity Configuration

> 📘 Parameter
>
> * Add CreateActivityRequest
> * Delete~~CreateActivityRequestModel~~

* GET/operations/activity/\{tenant\_id}/get\_configuration\_summary Get Activity Configuration Summary

> 📘 Parameter
>
> * Change service

* GET/operations/activity/\{tenant\_id}/list\_activity\_operations List Operations Activity Details by Resource & Resource Type

> 📘 Parameter
>
> * Change service

* PUT/operations/activity/\{tenant\_id}/update/\{cloud\_account\_id}/\{action\_name} Update Activity Configuration

> 📘 Parameter
>
> * Add UpdateActivityRequest
> * Delete~~UpdateActivityRequestModel~~

> 📘 Return Type
>
> * Delete~~message~~//Update Activity Response

* PUT/operations/activity/\{tenant\_id}/\{cloud\_account\_id}/update/\{activity\_id}/\{action\_name} Update Activity Configuration Details

> 📘 Return Type
>
> * Delete~~message~~//Update Activity Response

* POST/operations/automation/blueprints/\{tenant\_id}/create Create Blueprints

> 📘 Return Type
>
> * Delete~~status~~//Status of the create call for the blueprint
> * Delete~~message~~//Message of the create call for the blueprint
> * Change blueprint\_id

* DELETE/operations/automation/blueprints/\{tenant\_id}/delete/\{blueprint\_id} Delete Blueprints

> 📘 Return Type
>
> * Delete~~status~~//Status of the delete call for the blueprint
> * Delete~~message~~//Message of the delete call for the blueprint

* PUT/operations/automation/blueprints/\{tenant\_id}/update/\{blueprint\_id} Update Blueprints

> 📘 Return Type
>
> * Delete~~status~~//Status of the update call for the blueprint
> * Delete~~message~~//Message of the update call for the blueprint

* POST/operations/automation/scripts/\{tenant\_id}/create Create Script Schedules

> 📘 Return Type
>
> * Delete~~status~~//Status of the Create Schedule Call
> * Delete~~message~~//Message of the Create Schedule Call
> * Change schedule\_id

* PUT/operations/automation/scripts/\{tenant\_id}/update/\{schedule\_id} Update Script Schedules

> 📘 Return Type
>
> * Delete~~status~~//Status of the Update Schedule Call
> * Delete~~message~~//Message of the Update Schedule Call

* POST/operations/automation/templates/\{tenant\_id}/create Create Template Schedules

> 📘 Return Type
>
> * Delete~~status~~//Status of the Create Schedule Call
> * Delete~~message~~//Message of the Create Schedule Call
> * Change schedule\_id

* PUT/operations/automation/templates/\{tenant\_id}/update/\{schedule\_id} Update Template Schedules

> 📘 Return Type
>
> * Delete~~status~~//Status of the Update Schedule Call
> * Delete~~message~~//Message of the Update Schedule Call

* DELETE/operations/automation/\{tenant\_id}/delete/\{schedule\_id} Delete Template and Script Schedules

> 📘 Return Type
>
> * Delete~~status~~//Status of the Delete Schedule Call
> * Delete~~message~~//Message of the Delete Schedule Call

* POST/operations/monitoring\_and\_alerts/cloud\_accounts/\{tenant\_id}/apply\_template Apply Operations Alert Configuration

> 📘 Parameter
>
> * Add ApplyTemplateRequest.regions//Select the regions to which the template to be applied, when the AWS cloud account is selected
> * Add ApplyTemplateRequest.resource\_groups//Select the resource\_groups to which the template to be applied, when the Azure cloud account is selected

> 📘 Return Type
>
> * Delete~~message~~

* GET/operations/monitoring\_and\_alerts/cloud\_accounts/\{tenant\_id}/list\_cloud\_account\_configurations List Operations Alert Configuration by Cloud Account

> 📘 Return Type
>
> * Delete~~message~~

* GET/operations/monitoring\_and\_alerts/cloud\_accounts/\{tenant\_id}/list\_cloud\_account\_details Get Service Details For Operations Alert Configuration

> 📘 Return Type
>
> * Add data//get service details response
> * Change message

* POST/operations/monitoring\_and\_alerts/cloud\_accounts/\{tenant\_id}/view\_applied View Applied Operations Alert Configuration

> 📘 Return Type
>
> * Delete~~message~~//Applied resource details retrieved successfully

* POST/operations/monitoring\_and\_alerts/monitoring\_templates/\{tenant\_id}/clone\_template Clone Operations Alert Configuration Templates

> 📘 Parameter
>
> * Add CloneTemplateRequest.regions//Select regions when scope is selected as region for an AWS cloud
> * Add CloneTemplateRequest.resource\_groups//Select resource\_groups when scope is selected as resource\_group for an Azure cloud
> * Add CloneTemplateRequest.apply\_to\_existing\_resource//Select the check box, if wish to apply the configuration for existing resources also
> * Delete~~CloneTemplateRequest.constraints.option~~//Option Value of Tag Details
> * Delete~~CloneTemplateRequest.constraints.type~~//Type of Template Details
> * Delete~~CloneTemplateRequest.constraints.tags~~//Tag keys and Tag values of Template Details. eg) \{"XZV":["ZNCDF", "dfsgsg"]}
> * Change CloneTemplateRequest.is\_default

* POST/operations/monitoring\_and\_alerts/monitoring\_templates/\{tenant\_id}/create\_template Create Operations Alert Configuration Templates

> 📘 Parameter
>
> * Add CreateAlertTemplateRequest
> * Delete~~CreateTemplateRequest~~

* PUT/operations/monitoring\_and\_alerts/monitoring\_templates/\{tenant\_id}/edit\_template Update Operations Alert Configuration Template

> 📘 Return Type
>
> * Delete~~message~~//Edit template configuration response

* PUT/operations/monitoring\_and\_alerts/monitoring\_templates/\{tenant\_id}/edit\_template\_name Update Operations Alert Configuration Template Name

> 📘 Return Type
>
> * Delete~~message~~//Edit template name response

* PUT/operations/monitoring\_and\_alerts/monitoring\_templates/\{tenant\_id}/enable\_default\_template Set Default Options Operations Alert Configuration

> 📘 Return Type
>
> * Delete~~message~~//set template as default response

* GET/operations/monitoring\_and\_alerts/monitoring\_templates/\{tenant\_id}/list\_alert\_templates List Operations Alert Configuration Templates

> 📘 Return Type
>
> * Delete~~message~~

* POST/operations/monitoring\_and\_alerts/monitoring\_templates/\{tenant\_id}/resource\_metric\_hierarchy\_configuration List Operations Resource Metric Hierarchy Configuration

> 📘 Parameter
>
> * Change ResourceMetricHierarchyRequest.service (Added Enum)

* POST/recommendations/\{definition\_id}/resolve Resolve Definition Recommendation

> 📘 Parameter
>
> * Add ResolveDefRecommendationsRequest
> * Delete~~ResolveDefRecommendationsReqModel~~

> 📘 Return Type
>
> * Delete~~status~~//Status of pre-execute
> * Delete~~message~~//pre-execute

* POST/recommendations/\{definition\_id}/resolve\_preexecute Resolve Recommendation Action Preexecute

> 📘 Parameter
>
> * Add ExecuteResolveActionRecommendationsRequest
> * Delete~~ExecuteResolveActionRecommendationsReqModel~~

* POST/recommendations/\{tenant\_id}/resolve/\{recommendation\_id} Resolve Recommendation

> 📘 Parameter
>
> * Add ResolveRecommendationsRequest
> * Delete~~ResolveRecommendationsRequestModel~~

> 📘 Return Type
>
> * Delete~~status~~//Status of that HTTP call
> * Delete~~message~~//Message of HTTP call

* POST/recommendations/\{tenant\_id}/resolve\_preexecute/\{recommendation\_id} Resolve PreExecute Recommendation

> 📘 Parameter
>
> * Add ExecuteResolveRecommendationsRequest
> * Delete~~ExecuteResolveRecommendationsReqModel~~

* GET/resource/inventory/\{tenant\_id}/cloud\_account Getting the resources cloud account details based on the tenant

> 📘 Parameter
>
> * Change service\_name

* POST/resource/inventory/\{tenant\_id}/count Get Inventory Count

> 📘 Parameter
>
> * Change CategoryCountRequest.filters.service (Added Enum)

* POST/resource/inventory/\{tenant\_id}/filters List Inventory Filters

> 📘 Parameter
>
> * Add InventoryFilterRequest
> * Change service\_name
> * Delete~~InventoryFilterRequestModel~~

* POST/resource/inventory/\{tenant\_id}/resource\_listing Get Resource Listing

> 📘 Parameter
>
> * Change ResourceListingRequest.cloud (Added Enum)

* POST/resource/inventory/\{tenant\_id}/resources Get Inventory Details

> 📘 Parameter
>
> * Change InventoryResourceDetailsRequest.filters.service (Added Enum)

* GET/resource/posture/account\_or\_tenant/visibility List Resource Visibility Count

> 📘 Parameter
>
> * Change cloud

* GET/resource/posture/account\_or\_tenant/visibility/resources\_without\_locks\_or\_tags List Resource Visibility Details

> 📘 Parameter
>
> * Change cloud

* GET/resource/posture/list List Resource Posture Details

> 📘 Parameter
>
> * Change service\_name

* POST/resource/tags/\{tenant\_id}/remediation Create Resource Tag Remediation

> 📘 Parameter
>
> * Change CreateRemediationRequest.cloud (Added Enum)

* POST/resource/tags/\{tenant\_id}/remediation\_status/\{cloud} Get Resource Tag Remediation Status

> 📘 Parameter
>
> * Add GetRemediationStatusRequest
> * Delete~~GetRemediationStatusRequestModel~~

* POST/security/executive\_dashboard/threats/by\_cloud\_accounts Get Threat by Cloud Accounts

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

> 📘 Return Type
>
> * Change summary\_by\_accounts.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/threats/by\_region Get Threat by Region

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

> 📘 Return Type
>
> * Change summary\_by\_cloudprovider.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/threats/by\_resource\_category Get Threat by Resource Category

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

* POST/security/executive\_dashboard/threats/trend\_by\_severity Get Threats by Trend

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

* POST/security/executive\_dashboard/violations/by\_cloud\_account Get Config Violation by Cloud Account

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

> 📘 Return Type
>
> * Change summary\_by\_accounts.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/violations/by\_region Get Config Violation By Region

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

> 📘 Return Type
>
> * Change summary\_by\_cloudprovider.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/violations/by\_resource\_category Get Config Violation by Resource Category

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

* POST/security/executive\_dashboard/violations/trend\_by\_severity Get Config Violation trend by severity

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

* POST/security/executive\_dashboard/vulnerabilities/by\_cloud\_account Get Vulnerability by Cloud Account

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

> 📘 Return Type
>
> * Change summary\_by\_accounts.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/vulnerabilities/by\_region Get Vulnerability by Region

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

> 📘 Return Type
>
> * Change summary\_by\_cloudprovider.cloud\_provider (Added Enum)

* POST/security/executive\_dashboard/vulnerabilities/trend\_by\_severity Get Vulnerability by Trend

> 📘 Parameter
>
> * Change SecurityDashboardRequest.filter.clouds

* GET/security/posture/visibility/\{tenant\_id}/get/vulnerability List Security Vulnerability Details

> 📘 Parameter
>
> * Change services

> 📘 Return Type
>
> * Delete~~status~~//status response
> * Delete~~message~~//message response

* GET/security/posture/visibility/\{tenant\_id}/get/\{action\_name} List Security Visibility Details

> 📘 Parameter
>
> * Change services

> 📘 Return Type
>
> * Change count\_summary

* GET/security/posture/\{tenant\_id}/get/securityops/\{action\_name} Get Security Posture Details by Cloud Account & Cloud Service Provider

> 📘 Parameter
>
> * Change service\_name

* DELETE/self\_service/resource\_catalogs/\{tenant\_id}/\{catalog\_id} Delete Resource Catalog

> 📘 Return Type
>
> * Delete~~message~~//Resource deleted

* PUT/self\_service/resource\_catalogs/\{tenant\_id}/\{catalog\_id} Update Resource Catalog

> 📘 Return Type
>
> * Delete~~message~~//Resource Modified

* DELETE/self\_service/\{tenant\_id}/catalog/\{cloud\_account\_id} Delete Service Catalog

> 📘 Return Type
>
> * Delete~~message~~//Cloud Account Default values cleared successfully

* GET/tenants List Tenant

> 📘 Return Type
>
> * Add tenants.is\_default//Is the master tenant

* DELETE/tenants/\{tenant\_id} Delete Tenant

> 📘 Return Type
>
> * Delete~~message~~//Response message.

* GET/tenants/\{tenant\_id}/roles List Roles by Tenant

> 📘 Return Type
>
> * Delete~~roles.id~~//ID of the Role. This is an auto generated and unique in the Test Customer 1 system
> * Delete~~roles.name~~//Name of the role. This is unique in the Test Customer 1 system for a specific tenant
> * Delete~~roles.status~~//Status of the Role
> * Delete~~roles.access~~//List of access the role can perform in the tenant
> * Delete~~roles.role\_type~~//Type of the Role assigned to the user under a tenant
> * Delete~~roles.users~~//Count of users having the role attached under a tenant
> * Delete~~roles.description~~//Description of the role
> * Delete~~roles.created\_at~~//Date and time of role creation
> * Delete~~roles.category~~//Category of the specific role. Either default or custom
> * Delete~~roles.policies~~//List of policy available for a role

* GET/tenants/\{tenant\_id}/users List Users by Tenant

> 📘 Return Type
>
> * Delete~~users.user\_id~~//ID of the User. This is an auto generated and unique in the Test Customer 1 system
> * Delete~~users.username~~//Username is unique in the Test Customer 1 system. User can use this to login to Test Customer 1 portal in addition to email
> * Delete~~users.status~~//Current Status of the user - active or inactive. Inactive user cannot login or use AccessKeys
> * Delete~~users.email~~//Email of the User. This is unique in the Test Customer 1 system
> * Delete~~users.roles~~//List of roles assignments for the user. The same user can be assigned with different roles in a tenant

* PUT/users/change\_password/\{user\_id} Change Password

> 📘 Return Type
>
> * Delete~~status~~//Status of change password API call.
> * Delete~~message~~//Message of change password API call.

* POST/users/create Create User

> 📘 Return Type
>
> * Delete~~user\_id~~//ID of the newly created User

* DELETE/users/delete/\{user\_id} Delete User

> 📘 Return Type
>
> * Delete~~message~~//Response message.

* GET/users/filter-options List Users

> 📘 Return Type
>
> * Change tenants.cloud\_providers.cloud (Added Enum)
> * Change tenants.cloud\_providers.cloud\_accounts.status (Added Enum, Removed Enum)
> * Change tenants.cloud\_providers.cloud\_accounts.scope (Added Enum, Removed Enum)
> * Change tenants.integrated\_tool\_providers.tool (Added Enum, Removed Enum)
> * Change tenants.integrated\_tool\_providers.tool\_accounts.status (Added Enum, Removed Enum)
> * Change tenants.integrated\_tool\_providers.tool\_accounts.scope (Added Enum, Removed Enum)
