---
title: External APIs 5.2 (2503)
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

1. DELETE/budget/item/\{budget\_id} Delete Budget
2. GET/budget/\{budget\_id}/budget\_history List Budget History
3. GET/budget/\{budget\_id}/view List Budget Detail
4. PUT/budgets/threshold\_alerts/update Update Budget Threshold Alerts
5. POST/budgets/threshold\_alerts/view View Budget Threshold Alerts
6. POST/governance/guardrails/policies/batch List of policy details fetched for given policy uris or policy ids
7. POST/operations/azure\_patch\_management/report/trigger Azure Patch Management Report Trigger
8. POST/v1/agent/report/generate Schedule the generation of a report for Ai agent
9. GET/v1/agent/report/item/\{report\_id} Fetch an Ai agent report by ID
10. POST/v1/appsecops/applications/batch List of application details
11. POST/v1/appsecops/applications/create Creates an application
12. GET/v1/appsecops/applications/item/\{application\_id} Get the application details
13. POST/v1/appsecops/applications/item/\{application\_id} Update an application
14. POST/v1/appsecops/applications/list List of Applications
15. POST/v1/appsecops/dashboard/summary/portfolio\_hierarchy List all Portfolios along with its associated applications and projects
16. POST/v1/appsecops/dashboard/summary/sbom\_components List of all SBOMs along with its associated components
17. POST/v1/appsecops/dashboard/summary/sbom\_vulnerabilities List of all SBOM vulnerabilities
18. POST/v1/appsecops/dashboard/summary/version\_diff Summary of differences in vulnerability and component counts compared to the previous SBOM build
19. POST/v1/appsecops/dashboard/top\_actionable\_issues List top (x) actionable issues including vulnerabilities, threats and config violations
20. POST/v1/appsecops/dashboard/vulnerabilities/aggregation\_by\_component List of aggregated vulnerability count by component properties
21. POST/v1/appsecops/dashboard/vulnerabilities/trend\_by\_severity List of vulnerabilities count by severity
22. POST/v1/appsecops/portfolios/batch List of portfolio details
23. POST/v1/appsecops/portfolios/create Creates a portfolio
24. GET/v1/appsecops/portfolios/item/\{portfolio\_id} Get the portfolio details
25. POST/v1/appsecops/portfolios/item/\{portfolio\_id} Update the portfolio details
26. POST/v1/appsecops/portfolios/list List of portfolios
27. POST/v1/appsecops/projects/batch List of project details
28. POST/v1/appsecops/projects/create Creates a project
29. GET/v1/appsecops/projects/item/\{project\_id} Get the project details
30. POST/v1/appsecops/projects/item/\{project\_id} Update the project details
31. POST/v1/appsecops/projects/list List of projects
32. POST/v1/appsecops/sbom\_components/batch List of sbom component details
33. POST/v1/appsecops/sbom\_definition/batch List of SBOM definition details
34. POST/v1/appsecops/sbom\_definition/create Creates a SBOM definition
35. GET/v1/appsecops/sbom\_definition/item/\{sbom\_id} Get SBOM definition details
36. POST/v1/appsecops/sbom\_definition/item/\{sbom\_id} Update SBOM definition details
37. GET/v1/appsecops/sbom\_definition/item/\{sbom\_id}/list\_version List of versions for a SBOM definition
38. POST/v1/appsecops/sbom\_definition/list List of SBOM definitions
39. POST/v1/appsecops/sbom\_version/batch List of SBOM version details
40. POST/v1/appsecops/sbom\_version/create Creates a SBOM Version
41. POST/v1/appsecops/sbom\_version/diff/batch List of SBOM version difference details between the given SBOM version IDs and its corresponding predecessor version IDs
42. GET/v1/appsecops/sbom\_version/item/\{version\_id} Get SBOM version details
43. POST/v1/appsecops/sbom\_version/item/\{version\_id} Update SBOM version details
44. DELETE/v1/appsecops/sbom\_version/item/\{version\_id} Delete SBOM version
45. POST/v1/appsecops/sbom\_version/item/\{version\_id}/diff Fetch SBOM version component and vulnerability difference details
46. GET/v1/appsecops/sbom\_version/item/\{version\_id}/make-release Make SBOM version as the Release version
47. POST/v1/appsecops/vulnerabilities/prevalence/organization List of organization(s) details where the vulnerabilities are prevalent
48. POST/v1/secops/infra\_threats/batch Details of the given batch of threat IDs
49. POST/v1/secops/infra\_threats/list Lists of threat IDs captured for cloud resources
50. POST/v1/secops/infra\_vulnerabilities/batch Details of the given batch of vulnerability IDs
51. POST/v1/secops/infra\_vulnerabilities/list List of vulnerability IDs captured for cloud resources
52. POST/v1/secops/vulnerabilities/batch List of vulnerability details
53. POST/v1/well-architected-framework/assessment/report/batch List of assessment run report details
54. POST/v1/well-architected-framework/assessment/report/list Get a list of assessment run report ids for given filters
55. POST/v2/billing/cost\_and\_usage/aggregation/trend Retrieves the aggregated trend of usage, rate and cost over a specified time period
56. GET/v2/resources/\{inventory\_id}/dependent\_resources Fetch all dependent resources

## What's Decommissioned

1. GET~~/budget/\{tenant\_id}/\{budget\_id}/budget\_history~~ List Budget History
2. DELETE~~/budget/\{tenant\_id}/\{budget\_id}/delete~~ Delete Budget
3. GET~~/budget/\{tenant\_id}/\{budget\_id}/view~~ List Budget Detail
4. PUT\~\~/\{tenant\_id}/budgets/threshold\_alerts/update\~ Update Budget Threshold Alerts
5. POST~~/\{tenant\_id}/budgets/threshold\_alerts/view~~ View Budget Threshold Alerts

## What's Changed

1. POST/budget/create Create Budget
   * **Parameter**
     * Add BudgetCreateUpdateRequest.budget\_details.dimension//Dimension details for the budget. This is a unique ID and can be retrieved using the List Dimensions API.
     * Change BudgetCreateUpdateRequest.tenant\_id
     * Change BudgetCreateUpdateRequest.budget\_details.cloud\_account\_id
2. POST/budget/dashboard/budget\_alert\_exceeds\_count View Count Budget Alert Exceeds Summary
   * **Parameter**
     * Change BudgetSummaryRequest.filter\_params.cloud\_account\_id
3. POST/budget/dashboard/budget\_summary\_count View Count Budget Summary
   * **Parameter**
     * Change BudgetSummaryRequest.filter\_params.cloud\_account\_id
4. POST/budget/dashboard/list\_budgets View Budget Dashboard
   * **Parameter**
     * Add BudgetListRequest.dimension\_ids//Dimension IDs for the budget. This is a unique ID and can be retrieved using
     * Add BudgetListRequest.grouping\_rule\_ids//List of grouping rule IDs to be associated with the budget. This is a unique.
     * Change BudgetListRequest.cloud
     * Change BudgetListRequest.tenant\_ids
   * **Return Type**
     * Add budgets\_list.budget\_scope\_details.grouping\_rule\_ids
     * Add budgets\_list.budget\_scope\_details.dimension\_id
     * Add budgets\_list.budget\_scope\_details.name//name of the budget scope
     * Add budgets\_list.budget\_scope\_details.entity//entity type for the budget scope. This is a unique entity type and can be retrieved.
     * Add budgets\_list.budget\_scope\_details.values
5. PUT/budget/update Update Budget
   * **Parameter**
     * Add BudgetCreateUpdateRequest.budget\_details.dimension//Dimension details for the budget. This is a unique ID and can be retrieved using the List Dimensions API.
     * Change BudgetCreateUpdateRequest.tenant\_id
     * Change BudgetCreateUpdateRequest.budget\_details.cloud\_account\_id
6. POST/governance/guardrails/\{tenant\_id}/policies/batch List of policy details fetched for given policy uris
   * **Parameter**
     * Change PolicyDescriptionRequest.policy\_uris
7. POST/governance/guardrails/\{tenant\_id}/policies/list List Policies
   * **Return Type**
     * Change policies.scope
8. GET/tenants List Tenant
   * **Return Type**
     * Add tenants.dimension\_settings
9. PUT/tenants/\{tenant\_id} Update Tenant
   * **Parameter**
     * Add UpdateTenantRequest.dimension\_settings//Dimension Settings for this Tenant
10. GET/users/filter-options List Users
    * **Return Type**
      * Add tenants.dimension\_cost\_centers.currency//Currency for the account
11. POST/v1/agent/chat/item/\{chat\_id} Update the details of the chat
    * **Parameter**
      * Add AgentChatUpdateRequest.interrupt\_conversation//Indicates if the conversation should be interrupted
12. POST/v1/billing\_plans/list Fetch all Billing Plan definitions for the user
    * **Parameter**
      * Add BillingPlanDefinitionListRequest.filters.raw\_list\_cost\_adjusted\_billing\_plan//raw\_list\_cost\_adjusted\_billing\_plan
13. POST/v1/executive\_dashboard\_version/parseImport Parse Dashboard Definition Version
    * **Return Type**
      * Change flavor (Added Enum)
14. GET/v1/feature\_requirements/list List Feature requirements
    * **Return Type**
      * Change feature (Added Enum)
      * Change providers.mandatory\_dependent\_features
      * Change providers.optional\_dependent\_features
      * Change providers.ondemand\_dependent\_features
15. GET/v1/products/list List Products
    * **Return Type**
      * Change name
      * Change features
16. GET/v1/role\_templates/list List Role Templates
    * **Return Type**
      * Change policies.policy (Added Enum)
17. GET/v1/schedules/item/\{schedule\_id} Retrieve Schedule
    * **Return Type**
      * Add schedule\_id//ID of the schedule
      * Add name//Schedule Name
      * Add category//Category of the schedule.
      * Add source//Source of the schedule creation
      * Add description//Description of the schedule
      * Add recurrence//Re-occurrence of the schedule
      * Add next\_run//When will the schedule run for the next time
      * Add last\_run//When the last schedule triggered
      * Add end\_run//Upto when the schedule should run
      * Add schedule//Schedule date and time details
      * Add timezone//Timezone of the schedule
      * Add resource//ID of the resource which is scheduled. Can be retrieved using the respective List API
      * Add resource\_args//Input Parameters for the resource that is scheduled which is a JSON string
      * Add execution\_params//Execution parameters for the schedule.
      * Add notification\_configuration//Notification configuration for the schedule.
      * Add is\_active//Flag to represent whether the schedule is active or not.
      * Add is\_system\_schedule//Flag to represent whether the schedule is system scheduled or not.
      * Add tenant\_id//Tenant owning the schedule.
      * Add created\_at//When the schedule is created
      * Add created\_by//Who has created the schedule
      * Add updated\_at//When the schedule is updated
      * Add updated\_by//Who has updated the schedule
      * Add background\_job//Identity of the background job used for processing schedule. null if the job has completed
18. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/resource\_summary Summarize the tag posture matching the filtering criteria returning resource coverage counts
    * **Parameter**
      * Add TagPostureSummaryListRequest.filters.tag\_key//Tag key to filter resources by, used to evaluate governance coverage for a specific tag like 'owner' or 'environment'.
19. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/cloud\_account/list Returns a list of TagPostureCloudAccountSummary identifiers based on input filters
    * **Parameter**
      * Add TagPostureSummaryListRequest.filters.tag\_key//Tag key to filter resources by, used to evaluate governance coverage for a specific tag like 'owner' or 'environment'.
20. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/resource/list Returns a list of TagPostureResourceSummary identifiers based on input filters
    * **Parameter**
      * Add TagPostureSummaryListRequest.filters.tag\_key//Tag key to filter resources by, used to evaluate governance coverage for a specific tag like 'owner' or 'environment'.
21. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/workload\_summary/\{workload\_id}/resource/list Returns a batch of TagPostureWorkloadResourceSummary
    * **Parameter**
      * Add TagPostureSummaryListRequest.filters.tag\_key//Tag key to filter resources by, used to evaluate governance coverage for a specific tag like 'owner' or 'environment'.
22. DELETE/v1/waf-frameworks/\{tenant\_id}/best\_practice/delete Framework Best Practice Delete
    * **Parameter**
      * Add WellArchitectedFrameworkBestPractice.is\_automatable//Flag to indicate whether the best practice is automatable
23. GET/v1/well-architected-framework/assessment/report/item/\{report\_id} Fetch an assessment run report by ID
    * **Return Type**
      * Add failure\_message//Reason for report generation failure
      * Add status//Status of the report generation
      * Add triggered\_at//TimeStamp when assessment run report generation was triggered
      * Add completed\_at//TimeStamp when assessment run report generation was completed
24. POST/v1/well-architected-framework/\{tenant\_id}/best-practice/batch Batch Best Practices
    * **Return Type**
      * Add is\_automatable//Flag to indicate whether the best practice is automatable
25. POST/v1/well-architected-framework/\{tenant\_id}/best-practice/create Best practices Create
    * **Parameter**
      * Add WellArchitectedFrameworkBestPracticeRequest.best\_practices.is\_automatable//Flag to indicate whether the best practice is automatable
26. POST/v1/well-architected-framework/\{tenant\_id}/best-practice/update Best practice Update
    * **Parameter**
      * Add WellArchitectedFrameworkBestPractice.is\_automatable//Flag to indicate whether the best practice is automatable
    * **Return Type**
      * Add is\_automatable//Flag to indicate whether the best practice is automatable
27. POST/v2/audit/auditlog/list Audit List
    * **Parameter**
      * Change AuditLogListRequest.filters.event\_types
28. POST/v2/billing/line\_items\_summary List values for group\_by key used in service accounts
    * **Parameter**
      * Change BillingLineItemSummaryRequest.key.selector (Added Enum)
29. GET/v2/reports/item/\{report\_id} Fetch a report by ID
    * **Return Type**
      * Add attachment\_ids
      * Add status//Status of the report
      * Delete~~attachment\_id~~//ID of the attachment where the report contents are stored.
30. POST/v2/service\_account/create Create a new Service Account
    * **Parameter**
      * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
31. POST/v2/service\_account/item/\{service\_account\_id} Update Service Account details
    * **Parameter**
      * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
    * **Return Type**
      * Change onboarded\_features.feature (Added Enum)
32. GET/v2/service\_account/item/\{service\_account\_id} Get Service Account details
    * **Return Type**
      * Change onboarded\_features.feature (Added Enum)
33. GET/v2/service\_account/item/\{service\_account\_id}/credentials\_validation Validate Service Account Credentials
    * **Return Type**
      * Change onboarded\_features.feature (Added Enum)
34. POST/v2/service\_account/item/\{service\_account\_id}/dry\_run Validate update of Service Account details
    * **Parameter**
      * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
    * **Return Type**
      * Change onboarded\_features.feature (Added Enum)
35. POST/v2/service\_account/item/\{service\_account\_id}/extended\_dry\_run Validate update of Service Account details and check if the Governance Configuration can be accepted by the Cloud/Tool provider
    * **Parameter**
      * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
    * **Return Type**
      * Change onboarded\_features.feature (Added Enum)
36. POST/v2/service\_account/list List Service Accounts
    * **Parameter**
      * Change ServiceAccountListRequest.filters.onboarded\_any
      * Change ServiceAccountListRequest.filters.onboarded\_all
37. POST/v2/service\_account/summary Summarize Service Accounts
    * **Parameter**
      * Change ServiceAccountSummaryRequest.filters.onboarded\_any
      * Change ServiceAccountSummaryRequest.filters.onboarded\_all

# Changes Expected in Next Release

Refer to this link to know about the changes that can be expected in the next release -- [https://docs.corestack.io/v5.2/docs/2504](https://docs.corestack.io/v5.2/docs/2504)