---
title: External APIs 6.0 (2601)
excerpt: Released - May 2026
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: Release Notes
---
<br />

# Changelog

## What's New

1. `POST/v1/dimensions/precompute/status/batch`

2. `POST/v1/dimensions/precompute/trigger
   `

3. `POST/v1/resource/dashboard/trend/list List of infra resource details captured for given summary filters
   `

4. `POST/v1/resource/dashboard/trend/summary Retrieves trend summary of infrastructure resources
   `

5. `POST/v1/secops/dashboard/infra_misconfig/summary Get summary of infra mis-configurations aggregated by region, resource category, or account for a given tenant
   `

6. `POST/v1/secops/dashboard/infra_misconfig/summary_by_resource Get summary of infra mis-configurations aggregated by resource(s) for a given tenant
   `

7. `POST/v1/secops/dashboard/infra_misconfig/trend/list List of infra misconfigurations IDs captured for given summary filters
   `

8. `POST/v1/secops/dashboard/infra_misconfig/trend/summary Retrieves trend summary of infrastructure misconfigurations`

9. `POST/v1/secops/dashboard/infra_threats/summary Get summary of infra threats aggregated by region, resource category, or account for a given tenant
   `

10. `POST/v1/secops/dashboard/infra_threats/summary_by_resource Get summary of infra threats aggregated by resource(s) for a given tenant
    `

11. `POST/v1/secops/dashboard/infra_threats/trend/list List of infra threat IDs captured for given summary filters
    `

12. `POST/v1/secops/dashboard/infra_threats/trend/summary Retrieves trend summary of infrastructure threats
    `

13. `POST/v1/secops/dashboard/infra_vulnerabilities/summary Get summary of infra vulnerabilities aggregated by region, resource category, or account for a given tenant
    `

14. `POST/v1/secops/dashboard/infra_vulnerabilities/summary_by_resource Get summary of infra vulnerabilities aggregated by resource(s) for a given tenant
    `

15. `POST/v1/secops/dashboard/infra_vulnerabilities/trend/list List of infra vulnerability IDs captured for given summary filters`

16. `POST/v1/secops/dashboard/infra_vulnerabilities/trend/summary Retrieves trend summary of infrastructure vulnerabilities`

17. `POST/v2/cost_anomaly/dimension/trigger Trigger cost anomaly detection for a dimension, optionally filtered by grouping rules
    `

18. `GET/v2/service_account/item/{service_account_id}/gcp/buckets List Available GCS Buckets`

## What's Decommissioned

1. POST/~~v1/on_premises/utilization/metric~~

## What's Changed

1. `GET/access/posture/governance_summary/list Get Access Summary Count`

   Parameter

   * Change services
2. `GET/access/posture/governance_summary_dashboard Get Access Summary Dashboard Count`

   Parameter

   * Change services
3. `GET/access/posture/view_violations Get Access Violations
   `  
   Parameter

   * Change services
4. `POST/access/visibility/details Get Access Detail`

   Parameter

   * Change services
5. `GET/access/visibility/filter Get Access Visibility Filter`  
   Parameter

   * Change services
6. `POST/budget/dashboard/list_budgets View Budget Dashboard`  
   Parameter

   * Add BudgetListRequest.active_only//When true, returns only active budgets.
   * Add BudgetListRequest.start_date//ISO 8601 UTC datetime. When provided with end_date, filters to budgets whose period overlaps the given range.
   * Add BudgetListRequest.end_date//ISO 8601 UTC datetime. When provided with start_date, filters to budgets whose period overlaps the given range.
   * Change BudgetListRequest.service_name

   Return Type

   * Add budgets_list.scope.service_account_ids//Service account Ids.

   * Change budgets_list.scope.cloud
7. `POST/compliance/executive_dashboard/compliance Compliance Security Dashboard Summary`  
   Parameter  
   *
     Change SecurityDashboardRequest.filter.clouds
8. `POST/compliance/executive_dashboard/control_health Compliance Control Health by Control Categories`  
   Parameter

   * Change SecurityDashboardRequest.filter.clouds
9. `POST/compliance/executive_dashboard/risk Compliance Risks By Cloud Accounts`  
   Parameter

   * Change SecurityDashboardRequest.filter.clouds
10. `GET/compliance/{tenant_id}/standards List Compliance Standards`  
    Parameter

    * Change valid_service_type
11. `POST/compliance_posture/detail_for_policy/{policy_id} List Compliance posture DetailsForPolicies`  
    Parameter

    * Change ComplianceDetailsForPoliciesRequest.services
12. `POST/compliance_posture/summary_by_accounts List compliance_posture summary_by_accounts
    `  
    Parameter

    * Change ComplianceSummaryRequest.services
13. `POST/compliance_posture/summary_by_policies List Compliance posture SummaryByPolicies`  
    Parameter  
    *
    Change ComplianceSummaryByPoliciesRequest.services
14. `POST/cost/costoptimizer/optimizerate/license_benefit/hub_discounts License Benefit Hub Discounts`

    Parameter

    * Change LicenseBenefitHubDiscountsRequest.cloud_provider (Removed Enum)

    Return Type

    * Change summary_data.cloud_provider (Removed Enum)
15. `POST/cost/costoptimizer/optimizerate/license_benefit/saving_summary License Benefit Cost Savings Summary
    `  
    Parameter

    * Change LicenseBenefitSavingRequest.service_names
16. `GET/cost/costoptimizer/optimizeusage/{tenant_id}/cloud_accounts View Cloud Account_ID and Cloud Account Name
    `Parameter

    * Change service_name
17. `GET/cost/costoptimizer/optimizeusage/{tenant_id}/filter View Tenant Wise Currency's Or Cloud Account Type`  
    Parameter

    * Change service_name
18. `GET/cost/costoptimizer/optimizeusage/{tenant_id}/summary Tenant Wise Cost Summary
    `  
    Parameter

    * Change service_name
19. `GET/cost/costoptimizer/optimizeusage/{tenant_id}/top_recommendations View Resource Wise Cost Details Under Cloud Account ID`  
    Parameter

    * Add currency//select mode of currency
20. `POST/cost/executive_dashboard/cost_optimization_by_optimization_types cost optimization by optimization type`  
    Parameter

    * Change CostOptimizationByOptimizationTypesRequest.filter.clouds

    Return Type

    * Change cloud_provider (Removed Enum)
21. `POST/cost/executive_dashboard/cost_optimization_trend Get cost optimization trend`  
    Parameter

    * Change CostOptimizationTrendRequest.filter.clouds

    Return Type

    * Change cloud (Removed Enum)
22. `GET/cost/markups_and_discounts/{tenant_id}/list List Cost Markup Rules`  
    Return Type

    * Change service (Removed Enum)
23. `POST/cost/ri/recommendation List Recommendations`  
    Parameter

    * Change ListRIRecommendationsRequest.services
24. `GET/cost/ri/utilization/reservations List Cost Reservations & Utilization`  
    Parameter

    * Change service
25. `POST/governance/account/{tenant_id}/cloud_account/{cloud_account_id}/config_validation Config Validation Details
    `
    * Parameter
      Change ConfigValidationRequest.service_name (Removed Enum)
26. `POST/governance/guardrails/policies/batch List of policy details fetched for given policy uris or policy ids
    `  
    Return Type

    * Change severity (Added Enum)
27. `POST/governance/guardrails/{tenant_id}/policies Create Policy`  
    Parameter

    * Change CreatePolicyRequest.cloud
28. `POST/governance/guardrails/{tenant_id}/policies/batch List of policy details fetched for given policy uris`

    Return Type

    * Change severity (Added Enum)
29. `POST/governance/guardrails/{tenant_id}/policies/list List Policies`

    Return Type

    * Change policies.severity (Added Enum)
30. `GET/governance/guardrails/{tenant_id}/policies/{policy_id} Describe Policy
    `  
    Return Type

    * Change severity (Added Enum)
31. `PUT/governance/guardrails/{tenant_id}/policies/{policy_id} Update Policy
    `  
    Parameter

    * Change UpdatePolicyRequest.cloud
32. `POST/operation/posture/dashboard_summary List Operation Posture Details For Mobile Site
    `  
    Parameter

    * Change OperationPostureRequest.service_name (Removed Enum)
33. `GET/operations/activity/{tenant_id}/list_activity_operations List Operations Activity Details by Resource & Resource Type`  
    Parameter

    * Change service
34. `POST/operations/monitoring_and_alerts/monitoring_templates/{tenant_id}/resource_metric_hierarchy_configuration List Operations Resource Metric Hierarchy Configuration`  
    Parameter

    * Change ResourceMetricHierarchyRequest.service (Removed Enum)
35. `GET/resource/inventory/{tenant_id}/cloud_account Getting the resources cloud account details based on the tenant`  
    Parameter

    * Change service_name
36. `POST/resource/inventory/{tenant_id}/count Get Inventory Count`  
    Parameter

    * Change CategoryCountRequest.filters.service (Removed Enum)
37. `POST/resource/inventory/{tenant_id}/filters List Inventory Filters`  
    Parameter

    * Change service_name
38. `POST/resource/inventory/{tenant_id}/resource_listing Get Resource Listing`  
    Parameter

    * Change ResourceListingRequest.cloud (Removed Enum)
39. `POST/resource/inventory/{tenant_id}/resources Get Inventory Details`

    Parameter

    * Change InventoryResourceDetailsRequest.filters.service (Removed Enum)
40. `GET/resource/posture/account_or_tenant/visibility List Resource Visibility Count`  
    Parameter

    * Change cloud
41. `GET/resource/posture/account_or_tenant/visibility/resources_without_locks_or_tags List Resource Visibility Details
    `  
    Parameter

    * Change cloud
42. `GET/resource/posture/list List Resource Posture Details`  
    Parameter

    * Change service_name
43. `POST/security/executive_dashboard/threats/by_cloud_accounts Get Threat by Cloud Accounts
    `  
    Parameter

    * Change SecurityDashboardRequest.filter.clouds

    Return Type

    * Change summary_by_accounts.cloud_provider (Removed Enum)
44. `POST/security/executive_dashboard/threats/by_region Get Threat by Region`  
    Parameter

    * Change SecurityDashboardRequest.filter.clouds

    Return Type

    * Change summary_by_cloudprovider.cloud_provider (Removed Enum)
45. `POST/security/executive_dashboard/threats/by_resource_category Get Threat by Resource Category`
    Parameter

    * Change SecurityDashboardRequest.filter.clouds
46. `POST/security/executive_dashboard/threats/trend_by_severity Get Threats by Trend`  
    Parameter

    * Change SecurityDashboardRequest.filter.clouds
47. `POST/security/executive_dashboard/violations/by_cloud_account Get Config Violation by Cloud Account`  
    Parameter

    * Change SecurityDashboardRequest.filter.clouds

    Return Type

    * Change summary_by_accounts.cloud_provider (Removed Enum)
48. `POST/security/executive_dashboard/violations/by_region Get Config Violation By Region
    `  
    Parameter

    * Change SecurityDashboardRequest.filter.clouds

    Return Type

    * Change summary_by_cloudprovider.cloud_provider (Removed Enum)
49. `POST/security/executive_dashboard/violations/by_resource_category Get Config Violation by Resource Category`  
    Parameter

    * Change SecurityDashboardRequest.filter.clouds
50. `POST/security/executive_dashboard/violations/trend_by_severity Get Config Violation trend by severity`  
    Parameter

    * Change SecurityDashboardRequest.filter.clouds
51. `POST/security/executive_dashboard/vulnerabilities/by_cloud_account Get Vulnerability by Cloud Account`  
    Parameter

    * Change SecurityDashboardRequest.filter.clouds

    Return Type

    * Change summary_by_accounts.cloud_provider (Removed Enum)
52. `POST/security/executive_dashboard/vulnerabilities/by_region Get Vulnerability by Region`  
    Parameter

    * Change SecurityDashboardRequest.filter.clouds

    Return Type

    * Change summary_by_cloudprovider.cloud_provider (Removed Enum)
53. `POST/security/executive_dashboard/vulnerabilities/trend_by_severity Get Vulnerability by Trend`  
    Parameter

    * Change SecurityDashboardRequest.filter.clouds
54. `GET/security/posture/visibility/{tenant_id}/get/vulnerability List Security Vulnerability Details`  
    Parameter

    * Change services
55. `GET/security/posture/visibility/{tenant_id}/get/{action_name} List Security Visibility Details
    `  
    Parameter

    * Change services
56. `GET/security/posture/{tenant_id}/get/securityops/{action_name} Get Security Posture Details by Cloud Account & Cloud Service Provider`  
    Parameter

    * Change service_name
57. `GET/tenants List Tenant
    `  
    Return Type

    * Add tenants.cost_processing_settings
58. `PUT/tenants/{tenant_id} Update Tenant
    `  
    Parameter

    * Add UpdateTenantRequest.cost_processing_settings
59. `GET/users/filter-options List Users`  
    Return Type

    * Change tenants.cloud_providers.cloud (Removed Enum)
60. `POST/v1/admin/background_job/forwarding_check Internal
    `  
    Parameter

    * Change BackgroundJobForwardingCheckRequest.target_executor (Added Enum)

    * Change BackgroundJobForwardingCheckRequest.path_executors
61. `PUT/v1/admin/background_job/invalidation`  
    Parameter

    * Change BackgroundJobInvalidation.executors
62. `POST/v1/admin/background_job/list Returns a list of BackgroundJobs ids
    `  
    Parameter

    * Change BackgroundJobListRequest.filters.executor (Added Enum)
63. `POST/v1/admin/background_job/logger/set-level Sets the level of a logger`  
    Parameter

    * Change BackgroundJobLogger.executor (Added Enum)

    Return Type

    * Change executor (Added Enum)
64. `POST/v1/admin/background_job/loggers Returns a list of BackgroundJobs threads`  
    Parameter

    Change BackgroundJobLoggerRequest.executor (Added Enum)

    Return Type

    * Change executor (Added Enum)
65. `POST/v1/admin/background_job/queue Queues a Background Job`  
    Parameter

    * Change BackgroundJobQueueRequest.executor (Added Enum)
66. `POST/v1/admin/background_job/stacktrace Returns the frames for the executing BackgroundJob`  
    Return Type

    * Change executor (Added Enum)
67. `POST/v1/admin/background_job/stats Returns statistics about the selected executors`  
    Parameter

    * Change BackgroundJobStatisticsRequest.executor (Added Enum)
68. `POST/v1/admin/background_job/threads Returns a list of BackgroundJobs threads
    `  
    Parameter

    * Change BackgroundJobThreadRequest.executor (Added Enum)

    Return Type

    * Change executor (Added Enum)
69. `POST/v1/admin/request_audit/list Returns a list of BackgroundJobs ids`  
    Parameter

    * Change RequestAuditListRequest.filters.executor (Added Enum)
70. `POST/v1/admin/request_audit/profiler/config Requests to profile a endpoint or resource path`  
    Return Type

    * Change executor (Added Enum)
71. `POST/v1/admin/request_audit/profiler/status Get the list of endpoints currently profiled
    `  
    Return Type

    * Change executor (Added Enum)
72. `POST/v1/appsecops/dashboard/summary/sbom_vulnerabilities List of all SBOM vulnerabilities
    `  
    Return Type

    * Change results.top_cvss_metric.severity
73. `POST/v1/appsecops/dashboard/vulnerabilities/aggregation_by_component List of aggregated vulnerability count by component properties`  
    Return Type

    * Change severity
74. `POST/v1/appsecops/dashboard/vulnerabilities/trend_by_severity List of vulnerabilities count by severity
    `  
    Return Type
    * Add sbom_version_ids//List of sbom version ID(s) that are associated with the vulnerabilities detected in the time interval.
75. `POST/v1/appsecops/sbom_version/vulnerabilities/batch List of SBOM version vulnerabilities details
    `  
    Return Type

    * Change sbom_vulnerability_details_by_tenant.cvss_metrics.severity
76. `POST/v1/aws-security-hub/dashboard/findings/list Returns a list AWS Security Hub Findings ids`  
    Parameter

    * Change AwsSecurityHubFindingListRequest.filters.filters.clouds
77. `POST/v1/background_job_handler/configuration Fetch the configuration of a Background Job Handler
    `  
    Parameter

    * Change BackgroundJobHandlerConfigurationRequest.executor (Added Enum)
78. `POST/v1/background_job_handler/list Lists the active Background Job Handlers`  
    Parameter

    * Change BackgroundJobHandlerConfigurationRequest.executor (Added Enum)
79. `POST/v1/cost/costoptimizer/optimizerate/long_term_savings/recommended_reservations/savings_summary Saving Summary for Recommended Reservations
    `  
    Parameter

    * Change RecommendedReservationsSavingsSummaryRequest.services
80. `POST/v1/cost/tags/list Returns a list of CostTag ids
    `  
    Parameter

    * Change CostTagListRequest.filters.clouds
81. `POST/v1/executive_dashboard_version/parseImport Parse Dashboard Definition Version`  
    Return Type

    * Change cloud (Removed Enum)
82. `GET/v1/feature_requirements/list List Feature requirements`  
    Return Type

    * Change executor (Added Enum)
83. `POST/v1/integrations/servicenow/cmdb_config/list_inventory_attributes List Inventory Attributes for Resource`  
    Parameter

    * Change ServiceNowCmdbViewInventorySchemaRequest.service_name (Removed Enum)
84. `POST/v1/integrations/servicenow/cmdb_config/view_hierarchy View Cloud Schema Hierarchy`

    Parameter

    * Change ServiceNowCmdbCloudSchemaRequest.service_name (Removed Enum)
85. `GET/v1/master_accounts/item/{master_account_id} Master Account View
    `  
    Return Type

    * Add cost_processing_settings
86. `PUT/v1/master_accounts/item/{master_account_id} Master Account Update`  
    Parameter

    * Add MasterAccountDetails.cost_processing_settings

    Return Type

    * Add cost_processing_settings
87. `POST/v1/recommendations/resources/list Fetch a List of Resource Recommendation`  
    Parameter

    * Add ListResourceRecommendationRequest.sort//Sort criteria
88. `POST/v1/resource/virtual_machine_agents/list List VM Agents Details`  
    Parameter

    * Change VirtualMachineAgentsListRequest.filters.cloud (Removed Enum)
89. `GET/v1/role_templates/list List Role Templates`  
    Return Type

    * Change cloud_services
90. `POST/v1/secops/infra_threats/list Lists of threat IDs captured for cloud resources
    `  
    Parameter

    * Delete~~ThreatVulnerabilityRequest.filters.tenant_ids~~//List of Tenant IDs to filter the threats/vulnerabilities. This can be fetched from the List Tenants API call.

    * Delete~~ThreatVulnerabilityRequest.filters.filters~~//Query based on Cloud Providers, Cloud Account Ids, Statuses, Severities, Issue Types, Intents, ResourceCategories, ResourceTypes, Resources, Resource IDs and Vulnerability IDs

    * Change ThreatVulnerabilityRequest.sort.column (Added Enum)
91. `POST/v1/secops/infra_vulnerabilities/list List of vulnerability IDs captured for cloud resources
    `  
    Parameter

    * Delete~~ThreatVulnerabilityRequest.filters.tenant_ids~~//List of Tenant IDs to filter the threats/vulnerabilities. This can be fetched from the List Tenants API call.

    * Delete~~ThreatVulnerabilityRequest.filters.filters~~//Query based on Cloud Providers, Cloud Account Ids, Statuses, Severities, Issue Types, Intents, ResourceCategories, ResourceTypes, Resources, Resource IDs and Vulnerability IDs

    * Change ThreatVulnerabilityRequest.sort.column (Added Enum)
92. `POST/v1/secops/vulnerabilities/batch List of vulnerability details`  
    Return Type

    * Change cvss_metrics.severity
93. `POST/v1/tag_baselines/available_tags/list Returns a list of AvailableTags ids`  
    Parameter

    * Change TagBaselineAvailableTagListRequest.filters.filters.clouds
94. `POST/v1/tag_posture/snapshot/item/{snapshot_id}/resource_summary Summarize the tag posture matching the filtering criteria returning resource coverage counts
    `  
    Parameter

    * Change TagPostureSummaryListRequest.filters.filter.clouds
95. `POST/v1/tag_posture/snapshot/item/{snapshot_id}/summary/cloud_account/list Returns a list of TagPostureCloudAccountSummary identifiers based on input filters`  
    Parameter

    * Change TagPostureSummaryListRequest.filters.filter.clouds
96. `POST/v1/tag_posture/snapshot/item/{snapshot_id}/summary/resource/list Returns a list of TagPostureResourceSummary identifiers based on input filters`  
    Parameter

    * Change TagPostureSummaryListRequest.filters.filter.clouds
97. `POST/v1/tag_posture/snapshot/item/{snapshot_id}/workload_summary/{workload_id}/resource/list Returns a batch of TagPostureWorkloadResourceSummary
    `  
    Parameter

    * Change TagPostureSummaryListRequest.filters.filter.clouds
98. `GET/v1/waf-frameworks/{tenant_id}/framework/{framework_id}/sync Sync Framework from AWS or To AWS
    `  
    Return Type

    * Change valid_service_types
99. `POST/v1/well-architected-framework/{tenant_id}/framework/batch Batch Frameworks`  
    Return Type

    * Change valid_service_types
100. `POST/v1/well-architected-framework/{tenant_id}/framework/create Framework Create
     `  
     Parameter

     * Change WellArchitectedFramework.valid_service_types

     Return Type

     * Change valid_service_types
101. `POST/v1/well-architected-framework/{tenant_id}/framework/update Framework Update
     `  
     Parameter

     * Change WellArchitectedFramework.valid_service_types

     Return Type

     * Change valid_service_types
102. `POST/v1/workload-query/resource/filters/service-resource Returns list of WorkloadServiceResource with all possible filter values for the given cloud accounts`  
     Return Type

     * Change cloud (Removed Enum)
103. `POST/v2/operation/automation/templates/batch Template List Batch`  
     Return Type

     * Change services
     * Change resource_types.service_name (Removed Enum)
104. `POST/v2/schedule_recommendations/filters Schedule Recommendations Filters`  
     Parameter  

     * Change ScheduleRecommendationFiltersRequest.service_names

     Return Type

     * Change services
105. `POST/v2/schedule_recommendations/list_schedules Schedule Recommendations Schedule List
     `  
     Parameter

     * Change ScheduleRecommendationScheduleRequest.services
106. `POST/v2/schedule_recommendations/summary Schedule Recommendations Summary`  
     Parameter

     * Change ScheduleRecommendationSummaryRequest.service_names
107. `POST/v2/security/executive_dashboard/access/by_cloud_account Get Access Violation by Cloud Account`  
     Parameter

     * Change SecurityDashboardRequest.filter.clouds

     Return Type

     * Change cloud_provider (Removed Enum)
108. `POST/v2/security/executive_dashboard/access/by_region Get Access Violation By Region`  
     Parameter

     * Change SecurityDashboardRequest.filter.clouds

     Return Type

     * Change cloud_provider (Removed Enum)
109. `POST/v2/security/executive_dashboard/access/trend_by_severity Get Access Violation trend by severity
     `  
     Parameter

     * Change SecurityDashboardRequest.filter.clouds
