---
title: External APIs 5.4 (2504.1)
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: Release Notes
---
# Changelog

## What's New

1. `POST/v1/appsecops/sbom_version/vulnerabilities/batch List of SBOM version vulnerabilities details`
2. `POST/v1/billing/transaction/batch Batch billing transactions`
3. `POST/v1/billing/transaction/list List billing transactions`
4. `GET/v2/service_account/item/{service_account_id}/billing_metrics List billing metrics for a cloud account`

## What's Decommissioned

1. `GET/v1/agent/chat/item/{chat_id}/export Export the chat to SVG, PDF, PNG format`
2. `GET/v1/billing/master_account/{master_account_id}/balance Master Account Billing Balance Get`
3. `POST/v2/cost_anomaly/detect_anomaly Get Account wise daily Billing Cost Anomaly Resources`

## What's Changed

1. `GET/users/filter-options List Users`

   <Callout icon="📘" theme="info">
     **Return Type**

     * Add tenants.ai_providers
     * Add tenants.data_service_providers
     * Add tenants.other_service_providers
   </Callout>
2. `POST/v1/admin/background_job/forwarding_check Internal`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change BackgroundJobForwardingCheckRequest.target_executor (Added Enum)
     * Change BackgroundJobForwardingCheckRequest.path_executors
   </Callout>
3. `PUT/v1/admin/background_job/invalidation`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change BackgroundJobInvalidation.executors
   </Callout>
4. `POST/v1/admin/background_job/list Returns a list of BackgroundJobs ids`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change BackgroundJobListRequest.filters.executor (Added Enum)
   </Callout>
5. `POST/v1/admin/background_job/logger/set-level Sets the level of a logger`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change BackgroundJobLogger.executor (Added Enum)
   </Callout>

   <Callout icon="📘" theme="info">
     **Return Type**

     * Change executor (Added Enum)
   </Callout>
6. `POST/v1/admin/background_job/loggers Returns a list of BackgroundJobs threads

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change BackgroundJobLoggerRequest.executor (Added Enum)
   </Callout>

   <Callout icon="📘" theme="info">
     **Return Type**

     * Change executor (Added Enum)
   </Callout>
7. `POST/v1/admin/background_job/queue Queues a Background Job`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change BackgroundJobQueueRequest.executor (Added Enum)
   </Callout>
8. `POST/v1/admin/background_job/stacktrace Returns the frames for the executing BackgroundJob`

   <Callout icon="📘" theme="info">
     **Return Type**

     * Change executor (Added Enum)
   </Callout>
9. `POST/v1/admin/background_job/stats Returns statistics about the selected executors`

   <Callout icon="📘" theme="info">
     **Parameter**

     * Change BackgroundJobStatisticsRequest.executor (Added Enum)
   </Callout>
10. `POST/v1/admin/background_job/threads Returns a list of BackgroundJobs threads`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobThreadRequest.executor (Added Enum)
    </Callout>

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>
11. `POST/v1/admin/request_audit/list Returns a list of BackgroundJobs ids`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change RequestAuditListRequest.filters.executor (Added Enum)
    </Callout>
12. `POST/v1/admin/request_audit/profiler/config Requests to profile a endpoint or resource path`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>
13. `POST/v1/admin/request_audit/profiler/status Get the list of endpoints currently profiled`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>
14. `POST/v1/appsecops/dashboard/summary/sbom_vulnerabilities List of all SBOM vulnerabilities`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add results.sbom_version_vulnerability_ids//List of sbom version vulnerability ID(s)
      * Add results.top_cvss_metric//Top CVSS metric of a vulnerability
      * Add results.description_from_sbom//Description of the vulnerability from the SBOM
      * Add results.references_from_sbom
      * Delete~~results.severity~~//Severity level of the vulnerability
    </Callout>
15. `POST/v1/background_job_handler/configuration Fetch the configuration of a Background Job Handler`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobHandlerConfigurationRequest.executor (Added Enum)
    </Callout>
16. `POST/v1/background_job_handler/list Lists the active Background Job Handlers`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change BackgroundJobHandlerConfigurationRequest.executor (Added Enum)
    </Callout>
17. `POST/v1/billing/master_account/{master_account_id}/transaction Record a transaction and Update the balance for the master account`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add MasterAccountBalanceUpdateRequest.user_name//Name of the user who made the balance update.
      * Delete~~MasterAccountBalanceUpdateRequest.user_id~~//Id of the user who made the balance update.
    </Callout>
18. `POST/v1/executive_dashboard_version/parseImport Parse Dashboard Definition Version`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add saas
    </Callout>
19. `GET/v1/feature_requirements/list List Feature requirements`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Change executor (Added Enum)
    </Callout>
20. `GET/v1/role_templates/list List Role Templates`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add saas_services//List of SaaS services supported for the role template
    </Callout>
21. `POST/v1/secops/vulnerabilities/batch List of vulnerability details`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Add aliases
    </Callout>
22. `POST/v1/tag_baselines/generate_tags Returns Generated Tags`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add TagBaselineGenerateRequest.scope//At what scope level the baseline should work
    </Callout>
23. `POST/v2/audit/auditlog/list Audit List`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Change AuditLogListRequest.filters.event_types
    </Callout>
24. `POST/v2/billing/extras List extra keys used in service accounts`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add BillingExtraKeysRequest.skip_service_account_grouping//If set, do not group by service account
    </Callout>
25. `POST/v2/billing/line_items_summary List values for group_by key used in service accounts`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add BillingLineItemSummaryRequest.skip_service_account_grouping//If set, do not group by service account
    </Callout>
26. `POST/v2/billing/tags List tag keys used in service accounts`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add BillingTagKeysRequest.skip_service_account_grouping//If set, do not group by service account
    </Callout>
27. `POST/v2/billing_metrics/batch Batch of Billing Metrics`

    <Callout icon="📘" theme="info">
      **Return Type**

      * Delete~~native_detail_types~~//Cloud account native details types
    </Callout>
28. `POST/v2/billing_metrics/create Create new Billing Metrics`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Delete~~BillingMetrics.native_detail_types~~//Cloud account native details types
    </Callout>

    <Callout icon="📘" theme="info">
      **Return Type**

      * Delete~~native_detail_types~~//Cloud account native details types
    </Callout>
29. `POST/v2/billing_metrics/item/{billing_metrics_id} Update Billing Metrics`

    <br />

    <Callout icon="📘" theme="info">
      **Parameter**

      * Delete~~BillingMetrics.native_detail_types~~//Cloud account native details types
    </Callout>

    <Callout icon="📘" theme="info">
      **Return Type**

      * Delete~~native_detail_types~~//Cloud account native details types
    </Callout>
30. `POST/v2/service_account/list List Service Accounts`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add ServiceAccountListRequest.filters.cluster_agent_statuses//Only include cluster accounts with these agent statuses.
    </Callout>
31. `POST/v2/service_account/summary Summarize Service Accounts`

    <Callout icon="📘" theme="info">
      **Parameter**

      * Add ServiceAccountSummaryRequest.filters.cluster_agent_statuses//Only include cluster accounts with these agent statuses.
    </Callout>

<br />