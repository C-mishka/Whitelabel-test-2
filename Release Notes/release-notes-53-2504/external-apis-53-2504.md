---
title: External APIs 5.3 (2504)
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: Release Notes
---
# Changelog

## What's New

1. `POST/v1/agent/conversations/item/{conversation_id}/interrupt Interrupt the processing conversation of the chat`
2. `GET/v1/agent/conversations/item/{conversation_id}/stream Stream the conversation response for the specified conversation ID`
3. `POST/v1/agent/feed Submit a new query for the specific agent and retrieve the agent's response for the given feed query`
4. `POST/v1/appsecops/container/findings/batch List of container finding details`
5. `POST/v1/appsecops/container/findings/ingest Ingest container security findings from external tools`
6. `POST/v1/appsecops/container/findings/list List of container security findings with filtering and pagination support`
7. `GET/v1/billing/master_account/{master_account_id}/balance Master Account Billing Balance Get`
8. `GET/v1/billing/master_account/{master_account_id}/summary Master Account Billing Summary`
9. `POST/v1/billing/master_account/{master_account_id}/transaction Record a transaction and Update the balance for the master account`
10. `GET/v1/billing/master_account/{master_account_id}/validate_balance Master Account Billing Balance Validate`
11. `POST/v1/resource/item/{service_account_id}/complete_upload Complete the Multiple Parts upload for the Kubernetes agent`
12. `POST/v1/resource/item/{service_account_id}/generate_presigned_url Get the Presigned url and other details for the Kubernetes agent`
13. `GET/v1/resource/item/{service_account_id}/kubernetes_manifest Get the attachment ID for the Kubernetes deployment configuration based on the given service account id`
14. `GET/v1/resource/item/{service_account_id}/sync Get the Job Sync Status of Kubernetes Cluster`
15. `POST/v1/resource/item/{service_account_id}/sync Update the Sync Status of Kubernetes Cluster`
16. `GET/v1/resource/kubernetes/item/{service_account_id}/configuration Get the current configuration of the Kubernetes Agent`
17. `POST/v2/billing/platform/tags List tag keys used in service accounts`
18. `POST/v2/cost_anomaly/detect_anomaly Get Account wise daily Billing Cost Anomaly Resources`
19. `POST/v2/cost_anomaly/dimension_grouping_rule/reject Reject Billing Cost Anomaly for Grouping Rule`
20. `POST/v2/cost_anomaly/dimension_grouping_rule_view Get grouping rule–wise daily cost anomalies`
21. `POST/v2/operations/resource_utilization_metrics/aggregate_trend Utilization metric aggregate trend endpoint`
22. `POST/v2/platform/task/assign Assign Platform Task to Service Account`
23. `POST/v2/platform/{service_account_id}/logs Send Logs from Platform Agent for Service Account`
24. `GET/v2/platform/{service_account_id}/task Check Assigned Platform Task for Service Account`
25. `POST/v2/platform/{service_account_id}/task Update Assigned Platform Task for Service Account`
26. `POST/v2/resource_inventory/batch Batch Service Resource Details`
27. `POST/v2/resource_inventory/list List Service Resources`
28. `GET/v2/service_account/item/{service_account_id}/github/repositories List the repositories in a gitHub account`
29. `GET/v2/{service_account_id}/scanner_configuration/list_master_rules List the governance scanner rules for a GitHub account`
30. `POST/v2/reports/item/{report_id} Fetch a report by ID`

## What's Deprecated

1. `GET/v2/reports/item/{report_id} Fetch a report by ID`

## What's Changed

1. `GET/access/posture/governance_summary/list Get Access Summary Count`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change services
   </Callout>

2. `GET/access/posture/governance_summary_dashboard Get Access Summary Dashboard Count`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change services
   </Callout>

3. `GET/access/posture/view_violations Get Access Violations`

   <br />

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change services
   </Callout>

4. `POST/access/visibility/details Get Access Detail`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change services
   </Callout>

5. `GET/access/visibility/filter Get Access Visibility Filter`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change services
   </Callout>

6. `POST/budget/dashboard/list_budgets View Budget Dashboard`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change BudgetListRequest.cloud
   </Callout>

   <br />

   <Callout icon="📘" theme="info">
     **Return Type**

     * Change budgets_list.budget_scope_details.clouds
   </Callout>

7. `POST/compliance/executive_dashboard/compliance Compliance Security Dashboard Summary`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change SecurityDashboardRequest.filter.clouds
   </Callout>

8. `POST/compliance/executive_dashboard/control_health Compliance Control Health by Control Categories`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change SecurityDashboardRequest.filter.clouds
   </Callout>

9. `POST/compliance/executive_dashboard/risk Compliance Risks By Cloud Accounts`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change SecurityDashboardRequest.filter.clouds
   </Callout>

10. `GET/compliance/{tenant_id}/standards List Compliance Standards`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change valid_service_type
    </Callout>

11. `POST/compliance_posture/detail_for_policy/{policy_id} List Compliance posture DetailsForPolicies`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change ComplianceDetailsForPoliciesRequest.services
    </Callout>

12. `POST/compliance_posture/summary_by_accounts List compliance_posture summary_by_accounts`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change ComplianceSummaryRequest.services
    </Callout>

13. `POST/compliance_posture/summary_by_policies List Compliance posture SummaryByPolicies`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change ComplianceSummaryByPoliciesRequest.services
    </Callout>

14. `POST/cost/costoptimizer/optimizerate/license_benefit/hub_discounts License Benefit Hub Discounts`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change LicenseBenefitHubDiscountsRequest.cloud_provider (Added Enum)
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change summary_data.cloud_provider (Added Enum)
    </Callout>

15. `POST/cost/costoptimizer/optimizerate/license_benefit/saving_summary License Benefit Cost Savings Summary`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change LicenseBenefitSavingRequest.service_names
    </Callout>

16. `GET/cost/costoptimizer/optimizeusage/{tenant_id}/cloud_accounts View Cloud Account_ID and Cloud Account Name`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change service_name
    </Callout>

17. `GET/cost/costoptimizer/optimizeusage/{tenant_id}/filter View Tenant Wise Currency's Or Cloud Account Type`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change service_name
    </Callout>

18. `GET/cost/costoptimizer/optimizeusage/{tenant_id}/summary Tenant Wise Cost Summary`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change service_name
    </Callout>

19. `POST/cost/executive_dashboard/cost_optimization_by_optimization_types cost optimization by optimization type`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change CostOptimizationByOptimizationTypesRequest.filter.clouds
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change cloud_provider (Added Enum)
    </Callout>

20. `POST/cost/executive_dashboard/cost_optimization_trend Get cost optimization trend`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change CostOptimizationTrendRequest.filter.clouds
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change cloud (Added Enum)
    </Callout>

21. `GET/cost/markups_and_discounts/{tenant_id}/list List Cost Markup Rules`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change service (Added Enum)
    </Callout>

22. `POST/cost/ri/recommendation List Recommendations`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change ListRIRecommendationsRequest.services
      * Change ListRIRecommendationsRequest.compute_forecast
    </Callout>

23. `GET/cost/ri/utilization/reservations List Cost Reservations & Utilization`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change service
    </Callout>

24. `POST/governance/account/{tenant_id}/cloud_account/{cloud_account_id}/config_validation Config Validation Details`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change ConfigValidationRequest.service_name (Added Enum)
    </Callout>

25. `POST/governance/guardrails/policies/batch List of policy details fetched for given policy uris or policy ids`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change services
    </Callout>

26. `POST/governance/guardrails/{tenant_id}/policies Create Policy`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change CreatePolicyRequest.cloud
    </Callout>

27. `POST/governance/guardrails/{tenant_id}/policies/batch List of policy details fetched for given policy uris`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change services
    </Callout>

28. `POST/governance/guardrails/{tenant_id}/policies/list List Policies`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change PolicyListRequest.services
    </Callout>

29. `PUT/governance/guardrails/{tenant_id}/policies/{policy_id} Update Policy`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change UpdatePolicyRequest.cloud
    </Callout>

30. `POST/operation/posture/dashboard_summary List Operation Posture Details For Mobile Site`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change OperationPostureRequest.service_name (Added Enum)
    </Callout>

31. `GET/operations/activity/{tenant_id}/list_activity_operations List Operations Activity Details by Resource & Resource` Type

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change service
    </Callout>

32. `POST/operations/monitoring_and_alerts/monitoring_templates/{tenant_id}/resource_metric_hierarchy_configuration List Operations Resource Metric Hierarchy Configuration`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change ResourceMetricHierarchyRequest.service (Added Enum)
    </Callout>

33. `GET/resource/inventory/{tenant_id}/cloud_account Getting the resources cloud account details based on the tenant`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change service_name
    </Callout>

34. `POST/resource/inventory/{tenant_id}/count Get Inventory Count`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change CategoryCountRequest.filters.service (Added Enum)
    </Callout>

35. `POST/resource/inventory/{tenant_id}/filters List Inventory Filters`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change service_name
    </Callout>

36. `POST/resource/inventory/{tenant_id}/resource_listing Get Resource Listing`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change ResourceListingRequest.cloud (Added Enum)
    </Callout>

37. `POST/resource/inventory/{tenant_id}/resources Get Inventory Details`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change InventoryResourceDetailsRequest.filters.service (Added Enum)
    </Callout>

38. `GET/resource/posture/account_or_tenant/visibility List Resource Visibility Count`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change cloud
    </Callout>

39. `GET/resource/posture/account_or_tenant/visibility/resources_without_locks_or_tags List Resource Visibility Details`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change cloud
    </Callout>

40. `GET/resource/posture/list List Resource Posture Details`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change service_name
    </Callout>

41. `POST/security/executive_dashboard/threats/by_cloud_accounts Get Threat by Cloud Accounts`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change summary_by_accounts.cloud_provider (Added Enum)
    </Callout>

42. `POST/security/executive_dashboard/threats/by_region Get Threat by Region`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change summary_by_cloudprovider.cloud_provider (Added Enum)
    </Callout>

43. `POST/security/executive_dashboard/threats/by_resource_category Get Threat by Resource Category`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

44. `POST/security/executive_dashboard/threats/trend_by_severity Get Threats by Trend`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

45. `POST/security/executive_dashboard/violations/by_cloud_account Get Config Violation by Cloud Account`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change summary_by_accounts.cloud_provider (Added Enum)
    </Callout>

46. `POST/security/executive_dashboard/violations/by_region Get Config Violation By Region`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change summary_by_cloudprovider.cloud_provider (Added Enum)
    </Callout>

47. `POST/security/executive_dashboard/violations/by_resource_category Get Config Violation by Resource Category`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

48. `POST/security/executive_dashboard/violations/trend_by_severity Get Config Violation trend by severity`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

49. `POST/security/executive_dashboard/vulnerabilities/by_cloud_account Get Vulnerability by Cloud Account`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change summary_by_accounts.cloud_provider (Added Enum)
    </Callout>

50. `POST/security/executive_dashboard/vulnerabilities/by_region Get Vulnerability by Region`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change summary_by_cloudprovider.cloud_provider (Added Enum)
    </Callout>

51. `POST/security/executive_dashboard/vulnerabilities/trend_by_severity Get Vulnerability by Trend`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change SecurityDashboardRequest.filter.clouds
    </Callout>

52. `GET/security/posture/visibility/{tenant_id}/get/vulnerability List Security Vulnerability Details`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change services
    </Callout>

53. `GET/security/posture/visibility/{tenant_id}/get/{action_name} List Security Visibility Details`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change services
    </Callout>

54. `GET/security/posture/{tenant_id}/get/securityops/{action_name} Get Security Posture Details by Cloud Account & Cloud Service Provider`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change service_name
    </Callout>

55. `GET/users/filter-options List Users`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add tenants.container_providers
      * Change tenants.cloud_providers.cloud (Added Enum)
    </Callout>

56. `POST/v1/admin/background_job/forwarding_check Internal`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobForwardingCheckRequest.target_executor (Added Enum)
      * Change BackgroundJobForwardingCheckRequest.path_executors
    </Callout>

57. `PUT/v1/admin/background_job/invalidation`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobInvalidation.executors
    </Callout>

58. `POST/v1/admin/background_job/list Returns a list of BackgroundJobs ids`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobListRequest.filters.executor (Added Enum)
    </Callout>

59. `POST/v1/admin/background_job/logger/set-level Sets the level of a logger`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobLogger.executor (Added Enum)
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>

60. `POST/v1/admin/background_job/loggers Returns a list of BackgroundJobs threads`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobLoggerRequest.executor (Added Enum)
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>

61. `POST/v1/admin/background_job/queue Queues a Background Job`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobQueueRequest.executor (Added Enum)
    </Callout>

62. `POST/v1/admin/background_job/stacktrace Returns the frames for the executing BackgroundJob`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>

63. `POST/v1/admin/background_job/stats Returns statistics about the selected executors`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobStatisticsRequest.executor (Added Enum)
    </Callout>

64. `POST/v1/admin/background_job/threads Returns a list of BackgroundJobs threads`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobThreadRequest.executor (Added Enum)
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>

65. `POST/v1/admin/request_audit/list Returns a list of BackgroundJobs ids`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change RequestAuditListRequest.filters.executor (Added Enum)
    </Callout>

66. `POST/v1/admin/request_audit/profiler/config Requests to profile a endpoint or resource path`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>

67. `POST/v1/admin/request_audit/profiler/status Get the list of endpoints currently profiled`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>

68. `POST/v1/agent/chat/create Create a new chat`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add AgentCreateChatRequest.tenant_id//ID of the tenant
    </Callout>

69. `POST/v1/agent/chat/item/{chat_id} Update the details of the chat`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Delete~~AgentChatUpdateRequest.interrupt_conversation~~//Indicates if the conversation should be interrupted
    </Callout>

70. `POST/v1/agent/query Submit a new query for the specified chat and retrieve the agent's response`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Delete~~conversation_details~~//Conversation details
      * Delete~~suggested_prompts~~//List of suggested prompt based on the query
    </Callout>

71. `POST/v1/appsecops/dashboard/top_actionable_issues List top (x) actionable issues including vulnerabilities, threats and config violations`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add AppSecopsTopActionableIssuesRequest.list_context//Optional list context
      * Add AppSecopsTopActionableIssuesRequest.filters//Filters for the request
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add results//List of result identifiers
      * Add next_list_context//List context
    </Callout>

72. `POST/v1/appsecops/dashboard/vulnerabilities/aggregation_by_component List of aggregated vulnerability count by component properties`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add days_range//Time range bucket for grouping vulnerabilities based on NVD published date or SBOM created date
      * Add vulnerability_ids//List of vulnerability IDs associated with the component
    </Callout>

73. `POST/v1/appsecops/sbom_components/batch List of sbom component details`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add external_references.type//Type of reference (e.g., advisory, report, fix)
      * Delete~~external_references.reference_type~~//External reference type
    </Callout>

74. `POST/v1/aws-security-hub/dashboard/findings/list Returns a list AWS Security Hub Findings ids`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change AwsSecurityHubFindingListRequest.filters.filters.clouds
    </Callout>

75. `POST/v1/background_job_handler/configuration Fetch the configuration of a Background Job Handler`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobHandlerConfigurationRequest.executor (Added Enum)
    </Callout>

76. `POST/v1/background_job_handler/list Lists the active Background Job Handlers`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobHandlerConfigurationRequest.executor (Added Enum)
    </Callout>

77. `POST/v1/cost/costoptimizer/optimizerate/long_term_savings/recommended_reservations/savings_summary Saving Summary for Recommended Reservations`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change RecommendedReservationsSavingsSummaryRequest.services
    </Callout>

78. `POST/v1/cost/tags/list Returns a list of CostTag ids`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change CostTagListRequest.filters.clouds
    </Callout>

79. `POST/v1/dimensions/{dimension_definition_id}/set_state Set Dimension State`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add DimensionDefinitionSetStateRequest.is_cost_anomaly_detection_enabled//If True, Cost Anomaly Detection will be enabled for all grouping rules under this Dimension
    </Callout>

80. `POST/v1/executive_dashboard_version/parseImport Parse Dashboard Definition Version`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add platform//Platform for the dashboard. If not specified, the dashboard is considered multi-platform.
      * Add clusterType
      * Change cloud (Added Enum)
    </Callout>

81. `GET/v1/feature_requirements/list List Feature requirements`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>

82. `POST/v1/integrations/servicenow/cmdb_config/list_inventory_attributes List Inventory Attributes for Resource`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change ServiceNowCmdbViewInventorySchemaRequest.service_name (Added Enum)
    </Callout>

83. `POST/v1/integrations/servicenow/cmdb_config/view_hierarchy View Cloud Schema Hierarchy`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change ServiceNowCmdbCloudSchemaRequest.service_name (Added Enum)
    </Callout>

84. `GET/v1/master_accounts/item/{master_account_id} Master Account View`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add mcp_server_enabled//Checks if the account is mcp server enabled or not
    </Callout>

85. `PUT/v1/master_accounts/item/{master_account_id} Master Account Update`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add MasterAccountDetails.mcp_server_enabled//Checks if the account is mcp server enabled or not
    </Callout>

    <br />

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add mcp_server_enabled//Checks if the account is mcp server enabled or not
    </Callout>

86. `POST/v1/master_data/categories/list List Master data`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add MasterDataCategoryListRequest.filters.service_sub_category//Filter By service_sub_category
      * Change MasterDataCategoryListRequest.filters.cloud
      * Change MasterDataCategoryListRequest.filters.service_code
      * Change MasterDataCategoryListRequest.filters.service_name
      * Change MasterDataCategoryListRequest.filters.display_name
      * Change MasterDataCategoryListRequest.filters.generalized_category
      * Change MasterDataCategoryListRequest.filters.service_category
      * Change MasterDataCategoryListRequest.filters.service_type
    </Callout>

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add results.service_sub_category//Filter By service_sub_category
    </Callout>

87. `POST/v1/resource/virtual_machine_agents/list List VM Agents Details`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change VirtualMachineAgentsListRequest.filters.cloud (Added Enum)
    </Callout>

88. `GET/v1/role_templates/list List Role Templates`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add resources//List of resources supported for the role template
      * Change cloud_services
    </Callout>

89. `POST/v1/secops/vulnerabilities/batch List of vulnerability details`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add fix_available
      * Change vulnerability_id.type
    </Callout>

90. `POST/v1/tag_baselines/available_tags/list Returns a list of AvailableTags ids`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change TagBaselineAvailableTagListRequest.filters.filters.clouds
    </Callout>

91. `POST/v1/tag_posture/snapshot/item/{snapshot_id}/resource_summary Summarize the tag posture matching the filtering criteria returning resource coverage counts`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change TagPostureSummaryListRequest.filters.filter.clouds
    </Callout>

92. `POST/v1/tag_posture/snapshot/item/{snapshot_id}/summary/cloud_account/list Returns a list of TagPostureCloudAccountSummary identifiers based on input filters`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change TagPostureSummaryListRequest.filters.filter.clouds
    </Callout>

93. `POST/v1/tag_posture/snapshot/item/{snapshot_id}/summary/resource/list Returns a list of TagPostureResourceSummary identifiers based on input filters`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change TagPostureSummaryListRequest.filters.filter.clouds
    </Callout>

94. `POST/v1/tag_posture/snapshot/item/{snapshot_id}/workload_summary/{workload_id}/resource/list Returns a batch of TagPostureWorkloadResourceSummary`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change TagPostureSummaryListRequest.filters.filter.clouds
    </Callout>

95. `GET/v1/user/switch_account/{master_account_id} Switch Master Account`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add user.mcp_server_enabled//Checks if the account is mcp server enabled or not
    </Callout>

96. `GET/v1/user_details Get User session and roles details`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add user.mcp_server_enabled//Checks if the account is mcp server enabled or not
    </Callout>

97. `DELETE/v1/waf-frameworks/{tenant_id}/best_practice/delete Framework Best Practice Delete`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add WellArchitectedFrameworkBestPractice.is_none_of_the_above//Flag to indicate whether the best practice is None of the above
    </Callout>

98. `GET/v1/waf-frameworks/{tenant_id}/framework/{framework_id}/sync Sync Framework from AWS or To AWS`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add handle_none_of_the_above//Defines the framework's handling of the None of the above option, with permissible values: No or SeparateBP
      * Change valid_service_types
    </Callout>

99. `POST/v1/well-architected-framework/assessment-run-question/batch Get a batch of Assessment Run History Question details`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change answers.status (Added Enum)
    </Callout>

100. `POST/v1/well-architected-framework/assessment-run/item/{assessment_run_id}/answer Answer a question or best practice`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Change WellArchitectedFrameworkAssessmentRunAnswerRequest.answer.status (Added Enum)
     </Callout>

     <Callout icon="📘" theme="info">
       **Return Type**

       * Change answers.status (Added Enum)
     </Callout>

101. `POST/v1/well-architected-framework/{tenant_id}/best-practice/batch Batch Best Practices`

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add is_none_of_the_above//Flag to indicate whether the best practice is None of the above
     </Callout>

102. `POST/v1/well-architected-framework/{tenant_id}/best-practice/create Best practices Create`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add WellArchitectedFrameworkBestPracticeRequest.best_practices.is_none_of_the_above//Flag to indicate whether the best practice is None of the above
     </Callout>

103. `POST/v1/well-architected-framework/{tenant_id}/best-practice/update Best practice Update`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add WellArchitectedFrameworkBestPractice.is_none_of_the_above//Flag to indicate whether the best practice is None of the above
     </Callout>

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add is_none_of_the_above//Flag to indicate whether the best practice is None of the above
     </Callout>

104. `POST/v1/well-architected-framework/{tenant_id}/framework/batch Batch Frameworks`

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add handle_none_of_the_above//Defines the framework's handling of the None of the above option, with permissible values: No or SeparateBP
       * Change valid_service_types
     </Callout>

105. `POST/v1/well-architected-framework/{tenant_id}/framework/create Framework Create`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add WellArchitectedFramework.handle_none_of_the_above//Defines the framework's handling of the None of the above option, with permissible values: No or SeparateBP
       * Change WellArchitectedFramework.valid_service_types
     </Callout>

     <br />

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add handle_none_of_the_above//Defines the framework's handling of the None of the above option, with permissible values: No or SeparateBP
       * Change valid_service_types
     </Callout>

106. `POST/v1/well-architected-framework/{tenant_id}/framework/update Framework Update`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add WellArchitectedFramework.handle_none_of_the_above//Defines the framework's handling of the None of the above option, with permissible values: No or SeparateBP
       * Change WellArchitectedFramework.valid_service_types
     </Callout>

     <br />

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add handle_none_of_the_above//Defines the framework's handling of the None of the above option, with permissible values: No or SeparateBP
       * Change valid_service_types
     </Callout>

107. `POST/v1/workload-query/resource/filters/service-resource Returns list of WorkloadServiceResource with all possible filter values for the given cloud accounts`

     <Callout icon="📘" theme="info">
       **Return Type**

       * Change cloud (Added Enum)
     </Callout>

108. `POST/v2/audit/auditlog/list Audit List`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Change AuditLogListRequest.filters.event_types
       * Change AuditLogListRequest.filters.event_actions
     </Callout>

109. `POST/v2/billing/extras List extra keys used in service accounts`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add BillingExtraKeysRequest.for_platform//If set, query from billing platform extras collection.
     </Callout>

110. `POST/v2/billing/line_items_summary List values for group_by key used in service accounts`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add BillingLineItemSummaryRequest.for_platform//If set, redirect the query to billing platform line items summary collection
       * Add BillingLineItemSummaryRequest.key.kind//Value to use in Tags
       * Change BillingLineItemSummaryRequest.key.selector (Added Enum)
     </Callout>

111. `POST/v2/operation/automation/templates/batch Template List Batch`

     <Callout icon="📘" theme="info">
       **Return Type**

       * Change services
       * Change resource_types.service_name (Added Enum)
     </Callout>

112. `POST/v2/schedule_recommendations/filters Schedule Recommendations Filters`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Change ScheduleRecommendationFiltersRequest.service_names
     </Callout>

     <Callout icon="📘" theme="info">
       **Return Type**

       * Change services
     </Callout>

113. `POST/v2/schedule_recommendations/list_schedules Schedule Recommendations Schedule List`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Change ScheduleRecommendationScheduleRequest.services
     </Callout>

114. `POST/v2/schedule_recommendations/summary Schedule Recommendations Summary`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Change ScheduleRecommendationSummaryRequest.service_names
     </Callout>

115. `POST/v2/security/executive_dashboard/access/by_cloud_account Get Access Violation by Cloud Account`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Change SecurityDashboardRequest.filter.clouds
     </Callout>

     <Callout icon="📘" theme="info">
       **Return Type**

       * Change cloud_provider (Added Enum)
     </Callout>

116. `POST/v2/security/executive_dashboard/access/by_region Get Access Violation By Region`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Change SecurityDashboardRequest.filter.clouds
     </Callout>

     <Callout icon="📘" theme="info">
       **Return Type**

       * Change cloud_provider (Added Enum)
     </Callout>

117. `POST/v2/security/executive_dashboard/access/trend_by_severity Get Access Violation trend by severity`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Change SecurityDashboardRequest.filter.clouds
     </Callout>

118. `POST/v2/service_account/create Create a new Service Account`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add ServiceAccountDetails.resource_service_account_id//Reference to the Service Account under which the resource is provisioned.
       * Add ServiceAccountDetails.is_active_in_cloud//Indicates whether the account is active in the native cloud.
     </Callout>

119. `POST/v2/service_account/item/{service_account_id} Update Service Account details`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add ServiceAccountDetails.resource_service_account_id//Reference to the Service Account under which the resource is provisioned.
       * Add ServiceAccountDetails.is_active_in_cloud//Indicates whether the account is active in the native cloud.
     </Callout>

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add resource_service_account_id//Reference to the Service Account under which the resource is provisioned.
       * Add is_active_in_cloud//Indicates whether the account is active in the native cloud.
     </Callout>

120. `GET/v2/service_account/item/{service_account_id} Get Service Account details`

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add resource_service_account_id//Reference to the Service Account under which the resource is provisioned.
       * Add is_active_in_cloud//Indicates whether the account is active in the native cloud.
     </Callout>

121. `GET/v2/service_account/item/{service_account_id}/credentials_validation Validate Service Account Credentials`

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add resource_service_account_id//Reference to the Service Account under which the resource is provisioned.
       * Add is_active_in_cloud//Indicates whether the account is active in the native cloud.
     </Callout>

122. `POST/v2/service_account/item/{service_account_id}/dry_run Validate update of Service Account details`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add ServiceAccountDetails.resource_service_account_id//Reference to the Service Account under which the resource is provisioned.
       * Add ServiceAccountDetails.is_active_in_cloud//Indicates whether the account is active in the native cloud.
     </Callout>

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add resource_service_account_id//Reference to the Service Account under which the resource is provisioned.
       * Add is_active_in_cloud//Indicates whether the account is active in the native cloud.
     </Callout>

123. `POST/v2/service_account/item/{service_account_id}/extended_dry_run Validate update of Service Account details and check if the Governance Configuration can be accepted by the Cloud/Tool provider`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add ServiceAccountDetails.resource_service_account_id//Reference to the Service Account under which the resource is provisioned.
       * Add ServiceAccountDetails.is_active_in_cloud//Indicates whether the account is active in the native cloud.
     </Callout>

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add resource_service_account_id//Reference to the Service Account under which the resource is provisioned.
       * Add is_active_in_cloud//Indicates whether the account is active in the native cloud.
     </Callout>

124. `POST/v2/service_account/item/{service_account_id}/sync_status Trigger refresh of Sync Status`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add ServiceAccountSync.kubernetes_cluster_agent_sync_job//Kubernetes Agent Sync Job Data current status
       * Add ServiceAccountSync.kubernetes_cluster_agent_health//Kubernetes Agent Health current status
       * Add ServiceAccountSync.utilization_metrics_data//Utilization Metrics Dashboard for Metric Sync current status
     </Callout>

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add kubernetes_cluster_agent_sync_job//Kubernetes Agent Sync Job Data current status
       * Add kubernetes_cluster_agent_health//Kubernetes Agent Health current status
       * Add utilization_metrics_data//Utilization Metrics Dashboard for Metric Sync current status
     </Callout>

125. `GET/v2/service_account/item/{service_account_id}/sync_status Get Current Sync Status`

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add kubernetes_cluster_agent_sync_job//Kubernetes Agent Sync Job Data current status
       * Add kubernetes_cluster_agent_health//Kubernetes Agent Health current status
       * Add utilization_metrics_data//Utilization Metrics Dashboard for Metric Sync current status
     </Callout>

126. `GET/v2/service_account/item/{service_account_id}/sync_status_history Get Sync Status History`

     <Callout icon="📘" theme="info">
       **Return Type**

       * Add kubernetes_cluster_agent_sync_job//Kubernetes Agent Sync Job Data status history
       * Add kubernetes_cluster_agent_health//Kubernetes Agent Health status history
       * Add utilization_metrics_data//Utilization Metrics Dashboard for Metric Sync status history
     </Callout>

127. `POST/v2/service_account/list List Service Accounts`

     <Callout icon="📘" theme="info">
       **Parameter**



       * Add ServiceAccountListRequest.filters.include_resource_as_parent//Include accounts created as resources for the service account id
       * Add ServiceAccountListRequest.filters.resource_service_account_ids//Resource service account ID
       * Add ServiceAccountListRequest.filters.sync_status.kubernetes_cluster_agent_sync_job//Kubernetes Agent Sync Job Data current status
       * Add ServiceAccountListRequest.filters.sync_status.kubernetes_cluster_agent_health//Kubernetes Agent Health current status
       * Add ServiceAccountListRequest.filters.sync_status.utilization_metrics_data//Utilization Metrics Dashboard for Metric Sync current status
     </Callout>

128. `POST/v2/service_account/summary Summarize Service Accounts`

     <Callout icon="📘" theme="info">
       **Parameter**

       * Add ServiceAccountSummaryRequest.filters.include_resource_as_parent//Include accounts created as resources for the service account id
       * Add ServiceAccountSummaryRequest.filters.resource_service_account_ids//Resource service account ID
       * Add ServiceAccountSummaryRequest.filters.sync_status.kubernetes_cluster_agent_sync_job//Kubernetes Agent Sync Job Data current status
       * Add ServiceAccountSummaryRequest.filters.sync_status.kubernetes_cluster_agent_health//Kubernetes Agent Health current status
       * Add ServiceAccountSummaryRequest.filters.sync_status.utilization_metrics_data//Utilization Metrics Dashboard for Metric Sync current status
     </Callout>