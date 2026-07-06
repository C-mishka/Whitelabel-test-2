---
title: External APIs 4.4 (2403)
excerpt: Released - December 2024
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

1. GET/v1/policy/configuration/policy/\{policy\_id}/tenant/\{tenant\_id}/service\_account\_list List accounts for policy configuration
2. GET/v1/policy/configuration/\{policy\_id}/service\_account/\{service\_account\_id} Get Policy parameter configuration Account
3. POST/v1/policy/configuration/\{policy\_id}/service\_account/\{service\_account\_id} Update Policy parameter configuration Account
4. DELETE/v1/policy/configuration/\{policy\_id}/service\_account/\{service\_account\_id} Delete Policy parameter configuration Account
5. POST/v1/policy/configuration/\{policy\_id}/service\_account\_batch Get account policy configuration batch
6. GET/v1/policy/configuration/\{policy\_id}/tenant/\{tenant\_id} Get Policy parameter configuration tenant
7. POST/v1/policy/configuration/\{policy\_id}/tenant/\{tenant\_id} Update Policy parameter configuration Tenant
8. DELETE/v1/policy/configuration/\{policy\_id}/tenant/\{tenant\_id} Delete Policy parameter configuration Tenant
9. POST/v1/resource/tags/bulk\_remediation Create Bulk Resource Tag Remediation
10. POST/v1/resource/tags/bulk\_remediation\_status Return bulk Resource Tag Remediation Status
11. POST/v1/resource/tags/remediation/\{tenant\_id} Create Resource Tag Remediation
12. POST/v1/resource/virtual\_machine\_agents/batch Batch VM Agents Details
13. POST/v1/resource/virtual\_machine\_agents/list List VM Agents Details
14. POST/v1/schedules/batch Fetch a batch of schedules
15. POST/v1/schedules/create Creates a Schedule
16. GET/v1/schedules/item/\{schedule\_id} Retrieve Schedule
17. POST/v1/schedules/item/\{schedule\_id} Updates a Schedule
18. DELETE/v1/schedules/item/\{schedule\_id} Delete Schedule
19. POST/v1/schedules/item/\{schedule\_id}/set\_next\_execution Set Next Execution of a Schedule
20. GET/v1/schedules/item/\{schedule\_id}/skip\_next\_execution Skip next execution of a Schedule
21. POST/v1/schedules/list List Schedules of given category
22. POST/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/cost-estimate Initiates the cost estimation of a deployment run that could happen on a service account
23. GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/cost-estimate/\{background\_job\_id}/status Gets the cost estimation of a deployment run that could happen on a service account
24. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/resource/batch Returns a batch of TagPostureResources
25. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/resource\_summary Summarize the tag posture matching the filtering criteria returning resource coverage counts
26. GET/v1/tag\_posture/snapshot/item/\{snapshot\_id}/workload\_summary/\{workload\_id} Get a TagPostureSummary for Workload
27. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/workload\_summary/\{workload\_id}/resource/list Returns a batch of TagPostureWorkloadResourceSummary

## What's Decommissioned

1. GET ~~/governance/account/\{tenant\_id}/validate\_summary~~ Cloud Accounts Summary
2. POST ~~/operations/activity/\{tenant\_id}/create~~ Create New Activity Configuration
3. GET ~~/operations/activity/\{tenant\_id}/get\_configuration\_summary~~ Get Activity Configuration Summary
4. GET ~~/operations/activity/\{tenant\_id}/get\_notification/\{cloud\_account\_id}~~ Get Notification Based on Activity Configuration
5. GET ~~/operations/activity/\{tenant\_id}/list/\{cloud\_account\_id}~~ List Activities Based on Activity Configuration
6. PUT ~~/operations/activity/\{tenant\_id}/update/\{cloud\_account\_id}/\{action\_name}~~ Update Activity Configuration
7. PUT ~~/operations/activity/\{tenant\_id}/\{cloud\_account\_id}/update/\{activity\_id}/\{action\_name}~~ Update Activity Configuration Details
8. POST ~~/resource/tags/\{tenant\_id}/remediation~~ Create Resource Tag Remediation
9. POST ~~/resource/tags/\{tenant\_id}/remediation\_status/\{cloud}~~ Get Resource Tag Remediation Status
10. POST ~~/v1/well-architected-framework/\{tenant\_id}/policy-params/get~~ Get execution parameters for policy mapped to WAF framework
11. POST ~~/v1/well-architected-framework/\{tenant\_id}/policy-params/set~~ Configure execution parameters for policy mapped to WAF framework

## What's Changed

1. POST/cost/executive\_dashboard/cloud\_forecaster\_for\_six\_months Get cloud Forecaster for six months
   * **Parameter**
     * Add CloudForecasterForSixMonthsRequest.filter.resource\_filter//Resources filter to filter (all if missing)
2. POST/cost/executive\_dashboard/cost\_optimization\_by\_optimization\_types cost optimization by optimization type
   * **Parameter**
     * Add CostOptimizationByOptimizationTypesRequest.filter.resource\_filter//Resources filter to filter (all if missing)
3. POST/cost/executive\_dashboard/cost\_optimization\_trend Get cost optimization trend
   * **Parameter**
     * Add CostOptimizationTrendRequest.filter.resource\_filter//Resources filter to filter (all if missing)
4. POST/cost\_anomaly/billing\_cost\_anomaly Get Account wise daily Billing Cost Anomaly
   * **Parameter**
     * Add CostAnomalySummaryRequest.filter.resource\_filter//Resources filter to filter (all if missing)
5. POST/governance/guardrails/policies/\{tenant\_id}/create Create Policy Schedules
   * **Parameter**
     * Add UpdateScheduleRequest.attributes.service\_accounts//Service account id is unique can be obtained from the list cloud
     * Delete ~~UpdateScheduleRequest.attributes.cloud\_account~~//Cloud account id is unique can be obtained from the list cloud
6. PUT/governance/guardrails/policies/\{tenant\_id}/update/\{schedule\_id} Update Policy Schedules
   * **Parameter**
     * Add UpdateScheduleRequest.attributes.service\_accounts//Service account id is unique can be obtained from the list cloud
     * Delete ~~UpdateScheduleRequest.attributes.cloud\_account~~//Cloud account id is unique can be obtained from the list cloud
7. GET/operation/automation/scripts/\{tenant\_id} List Scripts
   * **Return Type**
     * Change scripts.platform
8. POST/operation/automation/scripts/\{tenant\_id} Create Script
   * **Parameter**
     * Change CreateScriptRequest.platform
9. POST/operation/automation/scripts/\{tenant\_id}/execute Execute Script
   * **Parameter**
     * Add ExecuteScriptRequest.job\_details//Execution input such as script/host details
     * Delete ~~ExecuteScriptRequest.host\_details~~//Execution input such as script/host details
10. PUT/operation/automation/\{tenant\_id}/scripts/\{script\_id} Update Script
    * **Parameter**
      * Change CreateScriptRequest.platform
11. GET/operation/automation/\{tenant\_id}/scripts/\{script\_id} Describe Script
    * **Return Type**
      * Change platform
12. POST/operations/automation/scripts/\{tenant\_id}/create Create Script Schedules
    * **Parameter**
      * Add UpdateScheduleRequestScript.attributes.service\_accounts//Service account id is unique can be obtained from the list cloud
      * Delete ~~UpdateScheduleRequestScript.attributes.cloud\_account~~//Cloud account id is unique can be obtained from the list cloud
13. PUT/operations/automation/scripts/\{tenant\_id}/update/\{schedule\_id} Update Script Schedules
    * **Parameter**
      * Add UpdateScheduleRequestScript.attributes.service\_accounts//Service account id is unique can be obtained from the list cloud
      * Delete ~~UpdateScheduleRequestScript.attributes.cloud\_account~~//Cloud account id is unique can be obtained from the list cloud
14. POST/operations/automation/templates/\{tenant\_id}/create Create Template Schedules
    * **Parameter**
      * Add UpdateScheduleRequest.attributes.service\_accounts//Service account id is unique can be obtained from the list cloud
      * Delete ~~UpdateScheduleRequest.attributes.cloud\_account~~//Cloud account id is unique can be obtained from the list cloud
15. PUT/operations/automation/templates/\{tenant\_id}/update/\{schedule\_id} Update Template Schedules
    * **Parameter**
      * Add UpdateScheduleRequest.attributes.service\_accounts//Service account id is unique can be obtained from the list cloud
      * Delete ~~UpdateScheduleRequest.attributes.cloud\_account~~//Cloud account id is unique can be obtained from the list cloud
16. POST/v1/aws-security-hub/dashboard/findings/list Returns a list AWS Security Hub Findings ids
    * **Parameter**
      * Add AwsSecurityHubFindingListRequest.filters.filters.resource\_filter//Resources filter to filter (all if missing)
17. POST/v1/cost/tags/list Returns a list of CostTag ids
    * **Parameter**
      * Add CostTagListRequest.filters.resource\_filter//Resources filter to filter (all if missing)
18. POST/v1/executive\_dashboard/batch Get Dashboard Definitions
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~user~~
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
19. POST/v1/executive\_dashboard/create Create new Dashboard Definition
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~user~~
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
20. GET/v1/executive\_dashboard/item/\{dashboard\_id} Get Dashboard Definition
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~user~~
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
21. GET/v1/executive\_dashboard/item/\{dashboard\_id}/history Get the history of a Dashboard Definition
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
22. POST/v1/executive\_dashboard\_version/batch Get Dashboard Versions
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
23. POST/v1/executive\_dashboard\_version/create Create new Dashboard Definition Version
    * **Parameter**
      * Delete ~~DashboardDefinitionVersion.sysId~~
      * Delete ~~DashboardDefinitionVersion.createdOn~~
      * Delete ~~DashboardDefinitionVersion.updatedOn~~
      * Delete ~~DashboardDefinitionVersion.version~~
      * Delete ~~DashboardDefinitionVersion.definition~~
      * Delete ~~DashboardDefinitionVersion.details~~
      * Delete ~~DashboardDefinitionVersion.predecessor~~
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
24. GET/v1/executive\_dashboard\_version/item/\{version\_id} Get Dashboard Definition Version
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
25. GET/v1/executive\_dashboard\_version/item/\{version\_id}/make-head Make Dashboard Definition Version the Head version
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
26. GET/v1/executive\_dashboard\_version/item/\{version\_id}/make-release Make Dashboard Definition Version the Release version
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
27. GET/v1/role\_templates/list List Role Templates
    * **Return Type**
      * Change policies.policy (Added Enum)
28. POST/v1/stacks-marketplace/stack-deployment/item/\{stack\_deployment\_id}/execute Execute Stacks Marketplace Stack Deployment
    * **Parameter**
      * Add StackMarketplaceStackDeploymentExecute.estimated\_cost//Estimated cost of the stack before deployment.
    * **Return Type**
      * Add estimated\_cost//Estimated cost of the stack before deployment.
29. POST/v1/tag\_baseline/batch Get Baselines
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~account\_id~~//Account owning the tag baseline
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete  ~~title~~//Name of the baseline
      * Delete ~~description~~//Description of the baseline
      * Delete ~~scope~~//At what scope level the baseline should work
      * Delete ~~is\_active~~//States if the baseline definition is active or not
30. POST/v1/tag\_baseline/create Create new Tag Baseline
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~account\_id~~//Account owning the tag baseline
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete  ~~title~~//Name of the baseline
      * Delete ~~description~~//Description of the baseline
      * Delete ~~scope~~//At what scope level the baseline should work
      * Delete ~~is\_active~~//States if the baseline definition is active or not
31. GET/v1/tag\_baseline/item/\{baseline\_id} Get Tag Baseline Definition
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~account\_id~~//Account owning the tag baseline
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete  ~~title~~//Name of the baseline
      * Delete ~~description~~//Description of the baseline
      * Delete ~~scope~~//At what scope level the baseline should work
      * Delete ~~is\_active~~//States if the baseline definition is active or not
32. GET/v1/tag\_baseline/item/\{baseline\_id}/history Get the history of a Tag Baseline Definition
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
33. POST/v1/tag\_baseline/item/\{baseline\_id}/set-state Set state of Tag Baseline Definition
    * **Parameter**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~account\_id~~//Account owning the tag baseline
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete  ~~title~~//Name of the baseline
      * Delete ~~description~~//Description of the baseline
      * Delete ~~scope~~//At what scope level the baseline should work
      * Delete ~~is\_active~~//States if the baseline definition is active or not
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~account\_id~~//Account owning the tag baseline
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete  ~~title~~//Name of the baseline
      * Delete ~~description~~//Description of the baseline
      * Delete ~~scope~~//At what scope level the baseline should work
      * Delete ~~is\_active~~//States if the baseline definition is active or not
34. POST/v1/tag\_baseline\_version/batch Get Dashboard Versions
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
35. POST/v1/tag\_baseline\_version/create Create new Tag Baseline Definition Version
    * **Parameter**
      * Delete ~~TagBaselineDefinitionVersion.sysId~~
      * Delete ~~TagBaselineDefinitionVersion.createdOn~~
      * Delete ~~TagBaselineDefinitionVersion.updatedOn~~
      * Delete ~~TagBaselineDefinitionVersion.version~~
      * Delete ~~TagBaselineDefinitionVersion.definition~~
      * Delete ~~TagBaselineDefinitionVersion.details~~
      * Delete ~~TagBaselineDefinitionVersion.predecessor~~
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
36. GET/v1/tag\_baseline\_version/item/\{version\_id} Get Tag Baseline Definition Version
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
37. GET/v1/tag\_baseline\_version/item/\{version\_id}/make-head Make Tag Baseline Definition Version the Head version
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
38. GET/v1/tag\_baseline\_version/item/\{version\_id}/make-release Make Tag Baseline Definition Version the Release version
    * **Return Type**
      * Delete ~~sysId~~
      * Delete ~~createdOn~~
      * Delete ~~updatedOn~~
      * Delete ~~version~~
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
39. POST/v1/tag\_baselines/available\_tags/list Returns a list of AvailableTags ids
    * **Parameter**
      * Add TagBaselineAvailableTagListRequest.filters.filters.resource\_filter//Resources filter to filter (all if missing)
40. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/cloud\_account/list Returns a list of TagPostureCloudAccountSummary identifiers based on input filters
    * **Parameter**
      * Add TagPostureSummaryListRequest.filters.workload\_id//Workload Id
      * Add TagPostureSummaryListRequest.filters.filter.resource\_filter//Resources filter to filter (all if missing)
      * Change TagPostureSummaryListRequest.sort.column (Added Enum)
41. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/resource/list Returns a list of TagPostureResourceSummary identifiers based on input filters
    * **Parameter**
      * Add TagPostureSummaryListRequest.filters.workload\_id//Workload Id
      * Add TagPostureSummaryListRequest.filters.filter.resource\_filter//Resources filter to filter (all if missing)
      * Change TagPostureSummaryListRequest.sort.column (Added Enum)
42. GET/v1/user/switch\_account/\{master\_account\_id} Switch Master Account
    * **Return Type**
      * Add user.products//Products enabled in the master account
      * Delete ~~alias~~//Alias details.
      * Delete ~~workflow~~//Workflow details
      * Delete ~~is\_full\_access~~//Whether full access or not.
      * Delete ~~dashboard\_reference~~//Dashboard reference.
      * Delete ~~payment~~//Payment list.
      * Delete ~~user\_product\_bundle\_name~~//Project Bundle Name of the users.
      * Change user.crm\_id
      * Change audit (Data Type)
43. GET/v1/user\_details Get User session and roles details
    * **Return Type**
      * Add user.products//Products enabled in the master account
      * Delete ~~alias~~//Alias details.
      * Delete ~~workflow~~//Workflow details
      * Delete ~~is\_full\_access~~//Whether full access or not.
      * Delete ~~dashboard\_reference~~//Dashboard reference.
      * Delete ~~payment~~//Payment list.
      * Delete ~~user\_product\_bundle\_name~~//Project Bundle Name of the users.
      * Change user.crm\_id
      * Change audit (Data Type)
44. POST/v1/well-architected-framework/assessment-definition/batch Get Dashboard Versions
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition
      * Delete ~~createdOn~~//Assessment Definition created on
      * Delete ~~updatedOn~~//Assessment Definition updated on
      * Delete ~~tenant\_id~~//Tenant owning the assessment
      * Delete ~~owner~~//Owner of the assessment
      * Delete ~~approver~~//Approver of the assessment
      * Delete ~~name~~//Name of the assessment
      * Delete ~~description~~//Description of the assessment
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete ~~is\_active~~//States if the assessment is active or not
      * Delete ~~notification\_configuration~~
45. POST/v1/well-architected-framework/assessment-definition/create Create new Assessment
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition
      * Delete ~~createdOn~~//Assessment Definition created on
      * Delete ~~updatedOn~~//Assessment Definition updated on
      * Delete ~~tenant\_id~~//Tenant owning the assessment
      * Delete ~~owner~~//Owner of the assessment
      * Delete ~~approver~~//Approver of the assessment
      * Delete ~~name~~//Name of the assessment
      * Delete ~~description~~//Description of the assessment
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete ~~is\_active~~//States if the assessment is active or not
      * Delete ~~notification\_configuration~~
46. GET/v1/well-architected-framework/assessment-definition/item/\{assessment\_id} Get Assessment Definition
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition
      * Delete ~~createdOn~~//Assessment Definition created on
      * Delete ~~updatedOn~~//Assessment Definition updated on
      * Delete ~~tenant\_id~~//Tenant owning the assessment
      * Delete ~~owner~~//Owner of the assessment
      * Delete ~~approver~~//Approver of the assessment
      * Delete ~~name~~//Name of the assessment
      * Delete ~~description~~//Description of the assessment
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete ~~is\_active~~//States if the assessment is active or not
      * Delete ~~notification\_configuration~~
47. GET/v1/well-architected-framework/assessment-definition/item/\{assessment\_id}/history Get the history of an Assessment Definition
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition Version
      * Delete ~~createdOn~~//Assessment Version created on
      * Delete ~~updatedOn~~//Assessment Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~version\_state~~//State of the version
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
48. POST/v1/well-architected-framework/assessment-definition/item/\{assessment\_id}/set-state Set state of Assessment Definition
    * **Parameter**
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.sysId~~//ID of the Assessment Definition
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.createdOn~~//Assessment Definition created on
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.updatedOn~~//Assessment Definition updated on
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.tenant\_id~~//Tenant owning the assessment
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.owner~~//Owner of the assessment
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.approver~~//Approver of the assessment
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.name~~//Name of the assessment
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.description~~//Description of the assessment
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.headVersion~~
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.releaseVersion~~
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.is\_active~~//States if the assessment is active or not
      * Delete ~~WellArchitectedFrameworkAssessmentDefinition.notification\_configuration~~
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition
      * Delete ~~createdOn~~//Assessment Definition created on
      * Delete ~~updatedOn~~//Assessment Definition updated on
      * Delete ~~tenant\_id~~//Tenant owning the assessment
      * Delete ~~owner~~//Owner of the assessment
      * Delete ~~approver~~//Approver of the assessment
      * Delete ~~name~~//Name of the assessment
      * Delete ~~description~~//Description of the assessment
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete ~~is\_active~~//States if the assessment is active or not
      * Delete ~~notification\_configuration~~
49. POST/v1/well-architected-framework/assessment-run-question/batch Get a batch of Assessment Run History Question details
    * **Return Type**
      * Add sync\_failure\_reason//Sync failure reason
      * Add answers.sync\_failure\_reason//Sync failure reason
50. POST/v1/well-architected-framework/assessment-run/batch Get a batch of assessment run details
    * **Return Type**
      * Add sync\_failure\_reason//Sync failure reason
51. POST/v1/well-architected-framework/assessment-run/create Start an assessment run for the assessment definition
    * **Return Type**
      * Add sync\_failure\_reason//Sync failure reason
52. GET/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id} Fetch the details for an assessment run by ID
    * **Return Type**
      * Add sync\_failure\_reason//Sync failure reason
53. POST/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id}/answer Answer a question or best practice
    * **Parameter**
      * Add WellArchitectedFrameworkAssessmentRunAnswerRequest.answer.sync\_failure\_reason//Sync failure reason
    * **Return Type**
      * Add sync\_failure\_reason//Sync failure reason
      * Add answers.sync\_failure\_reason//Sync failure reason
54. POST/v1/well-architected-framework/assessment-run/item/\{assessment\_run\_id}/set-state Set the state for an assessment run
    * **Return Type**
      * Add sync\_failure\_reason//Sync failure reason
55. POST/v1/well-architected-framework/assessment-version/batch Get Assessment Versions
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition Version
      * Delete ~~createdOn~~//Assessment Version created on
      * Delete ~~updatedOn~~//Assessment Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~version\_state~~//State of the version
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
56. POST/v1/well-architected-framework/assessment-version/create Create new Assessment Definition Version
    * **Parameter**
    * Delete ~~WellArchitectedFrameworkAssessmentDefinitionVersion.sysId~~//ID of the Assessment Definition Version
      * Delete ~~WellArchitectedFrameworkAssessmentDefinitionVersion.createdOn~~//Assessment Version created on
      * Delete ~~WellArchitectedFrameworkAssessmentDefinitionVersion.updatedOn~~//Assessment Version updated on
      * Delete ~~WellArchitectedFrameworkAssessmentDefinitionVersion.version~~//Version number
      * Delete ~~WellArchitectedFrameworkAssessmentDefinitionVersion.version\_state~~//State of the version
      * Delete ~~WellArchitectedFrameworkAssessmentDefinitionVersion.definition~~
      * Delete ~~WellArchitectedFrameworkAssessmentDefinitionVersion.details~~
      * Delete ~~WellArchitectedFrameworkAssessmentDefinitionVersion.predecessor~~
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition Version
      * Delete ~~createdOn~~//Assessment Version created on
      * Delete ~~updatedOn~~//Assessment Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~version\_state~~//State of the version
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
57. GET/v1/well-architected-framework/assessment-version/item/\{version\_id} Get Assessment Definition Version
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition Version
      * Delete ~~createdOn~~//Assessment Version created on
      * Delete ~~updatedOn~~//Assessment Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~version\_state~~//State of the version
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
58. GET/v1/well-architected-framework/assessment-version/item/\{version\_id}/make-head Make Assessment Definition Version the Head version
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition Version
      * Delete ~~createdOn~~//Assessment Version created on
      * Delete ~~updatedOn~~//Assessment Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~version\_state~~//State of the version
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
59. GET/v1/well-architected-framework/assessment-version/item/\{version\_id}/make-release Make Assessment Definition Version the Release version
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition Version
      * Delete ~~createdOn~~//Assessment Version created on
      * Delete ~~updatedOn~~//Assessment Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~version\_state~~//State of the version
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
60. GET/v1/well-architected-framework/assessment-version/item/\{version\_id}/set-state Set state of Assessment Definition Version
    * **Return Type**
      * Delete ~~sysId~~//ID of the Assessment Definition Version
      * Delete ~~createdOn~~//Assessment Version created on
      * Delete ~~updatedOn~~//Assessment Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~version\_state~~//State of the version
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
61. GET/v1/well-architected-framework/assessment/report/item/\{report\_id} Fetch an assessment run report by ID
    * **Return Type**
      * Add schedule\_id//Schedule ID of which the report to be generated
      * Add email\_recipients
62. POST/v1/workload-definition/batch Get Dashboard Versions
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition
      * Delete ~~createdOn~~//Workload Definition created on
      * Delete ~~updatedOn~~//Workload Definition updated on
      * Delete ~~tenant\_id~~//Tenant owning the workload
      * Delete ~~owner~~//Owner of the workload
      * Delete ~~name~~//Name of the workload
      * Delete ~~description~~//Description of the workload
      * Delete ~~workload\_type~~//Type of the workload
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete ~~is\_active~~//States if the workload is active or not
      * Delete ~~attachments~~//List of attachment IDs associated with this workload
63. POST/v1/workload-definition/create Create new Workload
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition
      * Delete ~~createdOn~~//Workload Definition created on
      * Delete ~~updatedOn~~//Workload Definition updated on
      * Delete ~~tenant\_id~~//Tenant owning the workload
      * Delete ~~owner~~//Owner of the workload
      * Delete ~~name~~//Name of the workload
      * Delete ~~description~~//Description of the workload
      * Delete ~~workload\_type~~//Type of the workload
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete ~~is\_active~~//States if the workload is active or not
      * Delete ~~attachments~~//List of attachment IDs associated with this workload
64. GET/v1/workload-definition/item/\{workload\_id} Get Workload Definition
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition
      * Delete ~~createdOn~~//Workload Definition created on
      * Delete ~~updatedOn~~//Workload Definition updated on
      * Delete ~~tenant\_id~~//Tenant owning the workload
      * Delete ~~owner~~//Owner of the workload
      * Delete ~~name~~//Name of the workload
      * Delete ~~description~~//Description of the workload
      * Delete ~~workload\_type~~//Type of the workload
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete ~~is\_active~~//States if the workload is active or not
      * Delete ~~attachments~~//List of attachment IDs associated with this workload
65. GET/v1/workload-definition/item/\{workload\_id}/history Get the history of a Workload Definition
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition Version
      * Delete ~~createdOn~~//Workload Definition Version created on
      * Delete ~~updatedOn~~//Workload Definition Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
66. POST/v1/workload-definition/item/\{workload\_id}/set-state Set state of Workload Definition
    * **Parameter**
      * Delete ~~WorkloadDefinition.sysId~~//ID of the Workload Definition
      * Delete ~~WorkloadDefinition.createdOn~~//Workload Definition created on
      * Delete ~~WorkloadDefinition.updatedOn~~//Workload Definition updated on
      * Delete ~~WorkloadDefinition.tenant\_id/~~//Tenant owning the workload
      * Delete ~~WorkloadDefinition.owner~~//Owner of the workload
      * Delete ~~WorkloadDefinition.name~~//Name of the workload
      * Delete ~~WorkloadDefinition.description~~//Description of the workload
      * Delete ~~WorkloadDefinition.workload\_type~~//Type of the workload
      * Delete ~~WorkloadDefinition.headVersion~~
      * Delete ~~WorkloadDefinition.releaseVersion~~
      * Delete ~~WorkloadDefinition.is\_active~~//States if the workload is active or not
      * Delete ~~WorkloadDefinition.attachments~~//List of attachment IDs associated with this workload
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition
      * Delete ~~createdOn~~//Workload Definition created on
      * Delete ~~updatedOn~~//Workload Definition updated on
      * Delete ~~tenant\_id~~//Tenant owning the workload
      * Delete ~~owner~~//Owner of the workload
      * Delete ~~name~~//Name of the workload
      * Delete ~~description~~//Description of the workload
      * Delete ~~workload\_type~~//Type of the workload
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete ~~is\_active~~//States if the workload is active or not
      * Delete ~~attachments~~//List of attachment IDs associated with this workload
67. POST/v1/workload-definition/set-state-bulk Set state in Bulk for Workload Definition
    * **Parameter**
      * Delete ~~payload.sysId~~//ID of the Workload Definition
      * Delete ~~payload.createdOn~~//Workload Definition created on
      * Delete ~~payload.updatedOn~~//Workload Definition updated on
      * Delete ~~payload.tenant\_id~~//Tenant owning the workload
      * Delete ~~payload.owner~~//Owner of the workload
      * Delete ~~payload.name~~//Name of the workload
      * Delete ~~payload.description~~//Description of the workload
      * Delete ~~payload.workload\_type~~//Type of the workload
      * Delete ~~payload.headVersion~~
      * Delete ~~payload.releaseVersion~~
      * Delete ~~payload.is\_active~~//States if the workload is active or not
      * Delete ~~payload.attachments~~//List of attachment IDs associated with this workload
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition
      * Delete ~~createdOn~~//Workload Definition created on
      * Delete ~~updatedOn~~//Workload Definition updated on
      * Delete ~~tenant\_id~~//Tenant owning the workload
      * Delete ~~owner~~//Owner of the workload
      * Delete ~~name~~//Name of the workload
      * Delete ~~description~~//Description of the workload
      * Delete ~~workload\_type~~//Type of the workload
      * Delete ~~headVersion~~
      * Delete ~~releaseVersion~~
      * Delete ~~is\_active~~//States if the workload is active or not
      * Delete ~~attachments~~//List of attachment IDs associated with this workload
68. POST/v1/workload-version/batch Get Workload Versions
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition Version
      * Delete ~~createdOn~~//Workload Definition Version created on
      * Delete ~~updatedOn~~//Workload Definition Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
69. POST/v1/workload-version/create Create new Workload Definition Version
    * **Parameter**
      * Delete ~~WorkloadDefinitionVersion.sysId~~//ID of the Workload Definition Version
      * Delete ~~WorkloadDefinitionVersion.createdOn~~//Workload Definition Version created on
      * Delete ~~WorkloadDefinitionVersion.updatedOn~~//Workload Definition Version updated on
      * Delete ~~WorkloadDefinitionVersion.version~~//Version number
      * Delete ~~WorkloadDefinitionVersion.definition~~
      * Delete ~~WorkloadDefinitionVersion.details~~
      * Delete ~~WorkloadDefinitionVersion.predecessor~~
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition Version
      * Delete ~~createdOn~~//Workload Definition Version created on
      * Delete ~~updatedOn~~//Workload Definition Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
70. GET/v1/workload-version/item/\{version\_id} Get Workload Definition Version
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition Version
      * Delete ~~createdOn~~//Workload Definition Version created on
      * Delete ~~updatedOn~~//Workload Definition Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
71. GET/v1/workload-version/item/\{version\_id}/make-head Make Workload Definition Version the Head version
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition Version
      * Delete ~~createdOn~~//Workload Definition Version created on
      * Delete ~~updatedOn~~//Workload Definition Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
72. GET/v1/workload-version/item/\{version\_id}/make-release Make Workload Definition Version the Release version
    * **Return Type**
      * Delete ~~sysId~~//ID of the Workload Definition Version
      * Delete ~~createdOn~~//Workload Definition Version created on
      * Delete ~~updatedOn~~//Workload Definition Version updated on
      * Delete ~~version~~//Version number
      * Delete ~~definition~~
      * Delete ~~details~~
      * Delete ~~predecessor~~
73. POST/v2/audit/auditlog/list Audit List
    * **Parameter**
      * Change AuditLogListRequest.filters.event\_types
74. POST/v2/service\_account/create Create a new Service Account
    * **Parameter**
      * Add ServiceAccountDetails.onboarded\_features.onboarded\_by//Name of the user who onboarded the feature.
75. GET/v2/service\_account/item/\{service\_account\_id} Get Service Account details
    * **Return Type**
      * Add onboarded\_features.onboarded\_by//Name of the user who onboarded the feature.
76. POST/v2/service\_account/item/\{service\_account\_id} Update Service Account details
    * **Parameter**
      * Add ServiceAccountDetails.onboarded\_features.onboarded\_by//Name of the user who onboarded the feature.
    * **Return Type**
      * Add onboarded\_features.onboarded\_by//Name of the user who onboarded the feature.
77. GET/v2/service\_account/item/\{service\_account\_id}/credentials\_validation Validate Service Account Credentials
    * **Return Type**
      * Add onboarded\_features.onboarded\_by//Name of the user who onboarded the feature.
78. POST/v2/service\_account/item/\{service\_account\_id}/dry\_run Validate update of Service Account details
    * **Parameter**
      * Add ServiceAccountDetails.onboarded\_features.onboarded\_by//Name of the user who onboarded the feature.
    * **Return Type**
      * Add onboarded\_features.onboarded\_by//Name of the user who onboarded the feature.
79. POST/v2/service\_account/item/\{service\_account\_id}/extended\_dry\_run Validate update of Service Account details and check if the Governance Configuration can be accepted by the Cloud/Tool provider
    * **Parameter**
      * Add ServiceAccountDetails.onboarded\_features.onboarded\_by//Name of the user who onboarded the feature.
    * **Return Type**
      * Add onboarded\_features.onboarded\_by//Name of the user who onboarded the feature.
80. GET/v2/service\_account/item/\{service\_account\_id}/sync\_status Get Current Sync Status
    * **Return Type**
      * Delete ~~cloudops\_\_log\_analytics~~//Log Analytics Data current status
81. POST/v2/service\_account/item/\{service\_account\_id}/sync\_status Trigger refresh of Sync Status
    * **Parameter**
      * Delete ~~ServiceAccountSync.cloudops\_\_log\_analytics~~//Log Analytics Data current status
    * **Return Type**
      * Delete ~~cloudops\_\_log\_analytics~~//Log Analytics Data current status
82. GET/v2/service\_account/item/\{service\_account\_id}/sync\_status\_history Get Sync Status History
    * **Return Type**
      * Delete ~~cloudops\_\_log\_analytics~~//Log Analytics Data status history
83. POST/v2/service\_account/list List Service Accounts
    * **Parameter**
      * Add ServiceAccountListRequest.filters.only\_restricted\_cloud//Only include accounts in restricted datacenters
      * Add ServiceAccountListRequest.filters.exclude\_restricted\_cloud//Exclude all accounts in restricted datacenters
      * Delete ~~ServiceAccountListRequest.filters.sync\_status.cloudops\_\_log\_analytics~~//Log Analytics Data current status
84. POST/v2/service\_account/summary Summarize Service Accounts
    * **Parameter**
      * Add ServiceAccountSummaryRequest.filters.only\_restricted\_cloud//Only include accounts in restricted datacenters
      * Add ServiceAccountSummaryRequest.filters.exclude\_restricted\_cloud//Exclude all accounts in restricted datacenters
      * Delete ~~ServiceAccountSummaryRequest.filters.sync\_status.cloudops\_\_log\_analytics~~//Log Analytics Data current status

## What's Coming in the Next Release (2404)?

### What's Changing

1. GET/operation/automation/template/\{tenant\_id}/jobs/list List Templates Jobs

* **Return Type**
  * Delete ~~jobs.incident\_reference~~//Incident reference details.

2. POST/operation/automation/templates/\{tenant\_id} Create Template

* **Parameter**
  * Change CreateTemplateRequest.description
  * Change CreateTemplateRequest.type

3. PUT/operation/automation/\{tenant\_id}/templates/\{template\_id} Update Template

* **Parameter**
  * Change CreateTemplateRequest.description
  * Change CreateTemplateRequest.type

4. POST/operation/automation/\{tenant\_id}/templates/\{template\_id}/execute Execute Template

* **Parameter**
  * Delete ~~TemplateExecuteRequest.incident\_reference~~//Incident reference.

5. POST/v1/admin/request\_audit/list Returns a list of BackgroundJobs ids

* **Parameter**
  * Change RequestAuditListRequest.sort.column (Removed Enum)

6. POST/v1/master\_accounts

* **Parameter**
  * Delete ~~CreateMasterAccountRequest.notification\_settings.support\_tool\_account\_id~~//Integrated Tool for support system

7. GET/v1/master\_accounts/item/\{master\_account\_id} Master Account View

* **Return Type**
  * Delete ~~notification\_settings.support\_tool\_account\_id~~//Integrated Tool for support system

8. PUT/v1/master\_accounts/item/\{master\_account\_id} Master Account Update

* **Parameter**
  * Delete ~~MasterAccountDetails.notification\_settings.support\_tool\_account\_id~~//Integrated Tool for support system
* **Return Type**
  * Delete ~~notification\_settings.support\_tool\_account\_id~~//Integrated Tool for support system
