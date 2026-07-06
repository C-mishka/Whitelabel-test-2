---
title: External APIs 5.1 (2502)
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

***

1. POST/cost\_anomaly/billing\_cost\_anomaly\_resources Get Account wise daily Billing Cost Anomaly Resources
2. POST/v1/dimensions/batch Batch Dimensions
3. POST/v1/dimensions/create Create a Dimension
4. GET/v1/dimensions/item/\{dimension\_definition\_id} Get a Dimension
5. DELETE/v1/dimensions/item/\{dimension\_definition\_id} Delete a Dimension
6. GET/v1/dimensions/item/\{dimension\_definition\_id}/history Get Dimension History
7. POST/v1/dimensions/list List Dimensions
8. POST/v1/dimensions/versions/batch Batch Dimension Versions
9. POST/v1/dimensions/versions/create Create Dimension Version
10. GET/v1/dimensions/versions/item/\{dimension\_definition\_version\_id} Get Dimension Version
11. PATCH/v1/dimensions/versions/item/\{dimension\_definition\_version\_id}/make-head Make Dimension Version Head
12. PATCH/v1/dimensions/versions/item/\{dimension\_definition\_version\_id}/make-release Make Dimension Version Release
13. POST/v1/dimensions/\{dimension\_definition\_id}/set\_state Set Dimension State
14. POST/v1/jira\_service\_management/project\_fields/list List Jira Service Management Project Fields
15. POST/v1/policies/policy\_jobs/batch List of policy job details
16. POST/v1/sso\_auth/tokens/\{sso\_name} Returns SSO Redirected url
17. POST/v1/tag\_baselines/enhance\_tags Get enhanced tags from the user's tags
18. POST/v1/tag\_baselines/generate\_tags Returns Generated Tags
19. POST/v2/billing/description/aggregation/trend Get description trend results
20. POST/v2/billing\_metrics/access/batch Batch of Billing Metric Access
21. POST/v2/billing\_metrics/access/create Create new Billing Metric Access
22. POST/v2/billing\_metrics/access/item/\{access\_id} Update Billing Metric Access
23. DELETE/v2/billing\_metrics/access/item/\{access\_id} Delete Billing Metric Access
24. POST/v2/billing\_metrics/access/list List Billing Metric Access
25. POST/v2/reports/generate Create a NextGen report
26. GET/v2/reports/item/\{report\_id} Fetch a report by ID
27. POST/v2/secops/dashboard/compliance/compliance\_by\_service\_account List Compliance summary by service accounts
28. POST/v2/secops/dashboard/compliance/compliance\_by\_tenant List Compliance summary by tenants
29. POST/v2/billing\_metrics/list List Billing Metrics

## What's Decommissioned

***

1. GET ~~/v2/billing\_metrics/list~~ List Billing Metrics

## What's Changed

***

1. GET/compliance/\{tenant\_id}/standards List Compliance Standards

   * ### Parameter

     * type change into not required
     * Change type
2. POST/cost\_anomaly/billing\_cost\_anomaly Get Account wise daily Billing Cost Anomaly

   * ### Return Type

     * Add details.service\_account\_level\_anomalies.resources.resource\_id//Name of the resource
     * Add details.service\_account\_level\_anomalies.resources.anomaly\_type//Anomaly Type of the cost. Example 'anomaly\_type':'above\_threshold'
     * Add details.service\_account\_level\_anomalies.resources.anomaly\_count//Product category wise anomaly count
     * Add details.service\_account\_level\_anomalies.resources.upper\_cost\_bound//Upper cost bound of daily cost anomaly summary
     * Add details.service\_account\_level\_anomalies.resources.lower\_cost\_bound//Lower cost bound of daily cost anomaly summary
     * Add details.service\_account\_level\_anomalies.resources.expected\_cost//Expected cost of daily cost anomaly summary
     * Add details.service\_account\_level\_anomalies.resources.actual\_cost//Actual cost of daily cost anomaly
     * Deletedetails.service\_account\_level\_anomalies.resources.resource\_name//Name of the resource
     * Change details.service\_account\_level\_anomalies.anomaly\_type (Removed Enum)
3. GET/tenants List Tenant

   * ### Return Type

     * Add tenants.activity\_queue\_notifications
4. GET/users/filter-options List Users

   * ### Return Type

     * Change tenants.integrated\_tool\_providers.tool (Added Enum)
5. POST/users/\{user\_id}/verify\_user/\{auth\_token} Verify User

   * ### Return Type

     * Add user\_name//user name
6. POST/v1/ai\_agent/chat/item/\{chat\_id} Chat History

   * ### Return Type

     * Add chats.suggestions//List of suggestions
7. POST/v1/ai\_agent/chat/item/\{chat\_id}/converse Returns the conversation

   * ### Return Type

     * Add suggestions//List of suggestions
8. POST/v1/billing\_plans/list Fetch all Billing Plan definitions for the user

   * ### Parameter

     * Add BillingPlanDefinitionListRequest.filters//Filters for the request
9. POST/v1/billing\_plans/version/parse\_import Parse Billing Plan Version

   * ### Return Type

     * Add rules.name//Name of the billing rule
10. GET/v1/role\_templates/list List Role Templates

```
*   Return Type:

    *   Change policies.policy (Added Enum)
    *   Change integrated\_tools
```

11. POST/v2/audit/auditlog/list Audit List

```
*   Parameter:
    
    *   Change AuditLogListRequest.filters.event\_types
```

12. POST/v2/billing/line\_items\_summary List values for group\_by key used in service accounts

```
*   Parameter
    
    *   Add BillingLineItemSummaryRequest.key.groups//List of custom groups to use with Dimension
    *   Change BillingLineItemSummaryRequest.key.selector (Added Enum)
    *   Change BillingLineItemSummaryRequest.key.key
```

13. POST/v2/billing\_metrics/batch Batch of Billing Metrics

```
*   Return Type:
    
    *   Add billing\_metric\_type//Types of Billing Metric.
    *   Add category//Categories of Billing Metric.
    *   Add native\_detail\_types//Cloud account native details types
    *   Deleteusers//List of users allowed to access this metrics
    *   Deleteuser\_groups//List of user groups that grant access to this metrics
    *   Deleteroles//List of roles that grant access to this metrics
    *   Change sys\_id
```

14. POST/v2/billing\_metrics/create Create new Billing Metrics

```
*   Parameter:
    
    *   Add BillingMetrics.billing\_metric\_type//Types of Billing Metric.
    *   Add BillingMetrics.category//Categories of Billing Metric.
    *   Add BillingMetrics.native\_detail\_types//Cloud account native details types
    *   DeleteBillingMetrics.users//List of users allowed to access this metrics
    *   DeleteBillingMetrics.user\_groups//List of user groups that grant access to this metrics
    *   DeleteBillingMetrics.roles//List of roles that grant access to this metrics
    *   Change BillingMetrics.sys\_id

*   Return Type:
    
    *   Add billing\_metric\_type//Types of Billing Metric.
    *   Add category//Categories of Billing Metric.
    *   Add native\_detail\_types//Cloud account native details types
    *   Deleteusers//List of users allowed to access this metrics
    *   Deleteuser\_groups//List of user groups that grant access to this metrics
    *   Deleteroles//List of roles that grant access to this metrics
    *   Change sys\_id
```

15. POST/v2/billing\_metrics/item/\{billing\_metrics\_id} Update Billing Metrics

```
*   Parameter:
    
    *   Add BillingMetrics.billing\_metric\_type//Types of Billing Metric.
    *   Add BillingMetrics.category//Categories of Billing Metric.
    *   Add BillingMetrics.native\_detail\_types//Cloud account native details types
    *   DeleteBillingMetrics.users//List of users allowed to access this metrics
    *   DeleteBillingMetrics.user\_groups//List of user groups that grant access to this metrics
    *   DeleteBillingMetrics.roles//List of roles that grant access to this metrics
    *   Change BillingMetrics.sys\_id

*   Return Type:
    
    *   Add billing\_metric\_type//Types of Billing Metric.
    *   Add category//Categories of Billing Metric.
    *   Add native\_detail\_types//Cloud account native details types
    *   Deleteusers//List of users allowed to access this metrics
    *   Deleteuser\_groups//List of user groups that grant access to this metrics
    *   Deleteroles//List of roles that grant access to this metrics
    *   Change sys\_id
```

16. DELETE/v2/billing\_metrics/item/\{billing\_metrics\_id} Delete Billing Metrics

```
*   Parameter:
    
    *   billing\_metrics\_id Notes The Id of Billing Metrics to delete. change into
    *   Change billing\_metrics\_id
```