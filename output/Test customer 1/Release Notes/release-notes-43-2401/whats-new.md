---
title: External APIs 4.3 (2401) - What's New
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

* PUT/v1/admin/background\_job/activation Sets the next activation time for the Background Job
* POST/v1/admin/background\_job/batch Returns a batch of BackgroundJobs
* PUT/v1/admin/background\_job/cancel Requests the cancellation of a job
* POST/v1/admin/background\_job/forwarding\_check Internal
* PUT/v1/admin/background\_job/invalidation
* POST/v1/admin/background\_job/list Returns a list of BackgroundJobs ids
* POST/v1/admin/background\_job/log Returns a batch of log entries for BackgroundJob
* POST/v1/admin/background\_job/logger/set-level Sets the level of a logger
* POST/v1/admin/background\_job/loggers Returns a list of BackgroundJobs threads
* PUT/v1/admin/background\_job/priority Sets the priority on Background Job
* POST/v1/admin/background\_job/queue Queues a Background Job
* POST/v1/admin/background\_job/stats Returns statistics about the selected executors
* POST/v1/admin/background\_job/threads Returns a list of BackgroundJobs threads
* POST/v1/admin/request\_audit/batch Returns a batch of RequestAuditEntries
* POST/v1/admin/request\_audit/cache/flush Clears the caching layer
* POST/v1/admin/request\_audit/describe Returns a list of endpoints active in the target executor
* POST/v1/admin/request\_audit/list Returns a list of BackgroundJobs ids
* GET/v1/admin/request\_audit/profile/\{request\_audit\_id} Streams the profiler's result for a request audit
* POST/v1/admin/request\_audit/profiler/auto\_trigger Configures the parameters for auto triggering the collection of profiling data
* POST/v1/admin/request\_audit/profiler/config Requests to profile a endpoint or resource path
* POST/v1/admin/request\_audit/profiler/status Get the list of endpoints currently profiled
* POST/v1/admin/request\_audit/statistics Returns hit counts for an endpoint or path in the target executor
* POST/v1/aws-security-hub/findings/filters/record\_state Returns list of AWS securityhub finding record state with all possible filter values for the given tenant
* POST/v1/compliance/control\_mapping/cleanup\_policy\_data Clean Up Unmapped Policy Data
* POST/v1/cost/estimated\_cost Returns a forecast monthly costs for service accounts
* POST/v1/cost/finops\_assessment\_trigger/\{tenant\_id}/\{cloud\_account\_id} Finops Assessment Trigger
* POST/v1/cost/resource\_wise\_billing\_monthly/aggregate Returns a resource wise monthly bill for given service account and sku list
* POST/v1/cost/resource\_wise\_billing\_monthly/latest Returns the latest resource wise monthly bill for given service account and resource id
* GET/v1/feature\_requirements/list List Feature requirements
* GET/v1/governance\_configuration/master\_account/\{master\_account\_id} Master Account Governance Configuration View
* POST/v1/governance\_configuration/master\_account/\{master\_account\_id} Set Master Account Governance Configuration
* DELETE/v1/governance\_configuration/master\_account/\{master\_account\_id} Delete Master Account Governance Configuration
* GET/v1/governance\_configuration/tenant/\{tenant\_id} Tenant Governance Configuration View
* POST/v1/governance\_configuration/tenant/\{tenant\_id} Set Tenant Governance Configuration
* DELETE/v1/governance\_configuration/tenant/\{tenant\_id} Delete Tenant Governance Configuration
* POST/v1/integrations/servicenow/cmdb\_sync/logs/batch Returns a batch of CMDB Sync Logs
* POST/v1/integrations/servicenow/cmdb\_sync/logs/list Returns a list CMDB Sync Log Ids
* POST/v1/integrations/servicenow/list\_assignment\_groups List ServiceNow User Groups
* GET/v1/integrations/servicenow/\{service\_account\_id}/request/attributes List ServiceNow Request Attributes
* GET/v1/integrations/servicenow/\{service\_account\_id}/request/service\_catalog\_hierarchy View ServiceNow Service Catalog Hierarchy
* GET/v1/integrations/zoho/\{service\_account\_id}/incident/sites List Zoho ServiceDesk Sites
* GET/v1/integrations/zoho/\{service\_account\_id}/incident/users List Zoho ServiceDesk Users
* GET/v1/master\_accounts/\{master\_account\_id}/roles List Roles by Master Account
* POST/v1/metric\_configuration Create Custom Metric Configuration
* POST/v1/metric\_configuration/batch Batch of Custom Metric Configuration
* POST/v1/metric\_configuration/item/\{metric\_configuration\_id} Update Custom Metric Configuration
* DELETE/v1/metric\_configuration/item/\{metric\_configuration\_id} Delete Custom Metric Configuration
* POST/v1/metric\_configuration/list List Custom Metric Configuration
* POST/v1/metric\_configuration/sync Manual Sync Custom Metric Configuration
* GET/v1/product\_bundles/list List Product Bundles
* GET/v1/products/list List Products
* POST/v1/resource/alert\_actions/\{service\_account\_id}/disable Disable Alert Rule
* POST/v1/resource/alert\_actions/\{service\_account\_id}/enable Enable Alert Rule
* POST/v1/resource/gcp/sku\_details\_for\_resource Get GCP sku details for the given resource
* POST/v1/resource/service\_resource\_inventory Get ServiceResourceInventory Details
* POST/v1/resource/smallest\_sku\_region Get unit price of smallest sku for a specific region
* POST/v1/resource/unit\_price Get unit price for list of resources
* GET/v1/role\_templates/list List Role Templates
* GET/v1/security/threat/\{service\_account\_id}/gcp/validate Threat Validation for GCP Services
* GET/v1/security/threat/\{service\_account\_id}/oci/validate Threat Validation for OCI services
* GET/v1/security/vulnerability/\{service\_account\_id}/gcp/validate Vulnerability Validation for GCP Services
* GET/v1/security/vulnerability/\{service\_account\_id}/oci/validate Vulnerability Validation for OCI services
* POST/v1/stacks-marketplace/products/batch Batch Stacks Marketplace Products
* POST/v1/stacks-marketplace/products/create Create Stacks Marketplace Product
* GET/v1/stacks-marketplace/products/item/\{product\_id} Get Stacks Marketplace Product
* POST/v1/stacks-marketplace/products/item/\{product\_id} Update Stacks Marketplace Product
* DELETE/v1/stacks-marketplace/products/item/\{product\_id} Delete Stacks Marketplace Product
* POST/v1/stacks-marketplace/products/list List Stacks Marketplace Products
* POST/v1/stacks-marketplace/stack-definition-versions/batch Batch Stacks Marketplace Stack Definition Versions
* POST/v1/stacks-marketplace/stack-definition-versions/create Create Stacks Marketplace Stack Definition Version
* GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id} Get Stacks Marketplace Stack Definition Version
* GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/make-head Make Stacks Marketplace Stack Definition Version Head
* GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/make-release Make Stacks Marketplace Stack Definition Version Release
* GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/publishing/\{master\_account\_id}/history Get Stacks Marketplace Stack Definitions Version Publishing History
* GET/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/publishing/\{master\_account\_id}/state Get State for Stacks Marketplace Stack Definition Version Publishing
* POST/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/publishing/\{master\_account\_id}/state Set State for Stacks Marketplace Stack Definition Version Publishing
* POST/v1/stacks-marketplace/stack-definition-versions/item/\{stack\_definition\_version\_id}/set-state Set Stacks Marketplace Stack Definition Version State
* POST/v1/stacks-marketplace/stack-definitions/batch Batch Stacks Marketplace Stack Definitions
* POST/v1/stacks-marketplace/stack-definitions/create Create Stacks Marketplace Stack Definition
* GET/v1/stacks-marketplace/stack-definitions/item/\{stack\_definition\_id} Get Stacks Marketplace Stack Definition
* GET/v1/stacks-marketplace/stack-definitions/item/\{stack\_definition\_id}/history Get Stacks Marketplace Stack Definition History
* POST/v1/stacks-marketplace/stack-definitions/item/\{stack\_definition\_id}/set-state Set Stacks Marketplace Stack Definition State
* POST/v1/stacks-marketplace/stack-definitions/list List Stacks Marketplace Stack Definitions
* POST/v1/stacks-marketplace/stack-deployment/batch Batch Stacks Marketplace Stack Deployments
* POST/v1/stacks-marketplace/stack-deployment/create Create Stacks Marketplace Stack Deployment
* POST/v1/stacks-marketplace/stack-deployment/history/batch Batch Stacks Marketplace Stack Deployment History
* GET/v1/stacks-marketplace/stack-deployment/item/\{stack\_deployment\_id} Get Stacks Marketplace Stack Deployment
* POST/v1/stacks-marketplace/stack-deployment/item/\{stack\_deployment\_id}/execute Execute Stacks Marketplace Stack Deployment
* GET/v1/stacks-marketplace/stack-deployment/item/\{stack\_deployment\_id}/history Get Stacks Marketplace Stack Deployment History
* POST/v1/stacks-marketplace/stack-deployment/list List Stacks Marketplace Stack Deployments
* POST/v1/user\_preferences/\{user\_id}/value/used Update updated\_at time for user preference
* POST/v2/operation/automation/templates/batch Template List Batch
* POST/v2/operation/automation/templates/list Template List
* GET/v2/operation/automation/\{tenant\_id}/templates/\{template\_id}/parameter\_schema Get Template Parameter Schema
* POST/v2/operation/automation/\{tenant\_id}/templates/\{template\_id}/validate\_parameters Validate parameters for a given template
* POST/v2/schedule\_recommendations/filters Schedule Recommendations Filters
* POST/v2/schedule\_recommendations/list\_resource\_schedule Schedule Recommendations Resource Schedule List
* POST/v2/schedule\_recommendations/list\_schedules Schedule Recommendations Schedule List
* POST/v2/schedule\_recommendations/overview Schedule Recommendations Overview
* POST/v2/schedule\_recommendations/postpone Postpone Schedule Recommendation
* POST/v2/schedule\_recommendations/reactivate Reactivate Schedule Recommendation
* POST/v2/schedule\_recommendations/reject Reject Schedule Recommendation
* POST/v2/schedule\_recommendations/remediate Remediate Schedule Recommendation
* POST/v2/schedule\_recommendations/resource\_details Schedule Recommendations Resource Details
* POST/v2/schedule\_recommendations/summary Schedule Recommendations Summary
* POST/v2/schedule\_recommendations/trigger\_cost\_savings\_calculation Trigger Cost Savings Calculation Schedule Recommendation
* POST/v2/schedule\_recommendations/utilization\_definitions Schedule Recommendations Utilization Definitions
* POST/v2/schedule\_recommendations/utilization\_metrics Schedule Recommendations Utilization Metrics
* GET/v2/self\_service/catalogs/hierarchy View Self Service Catalog Hierarchy
* GET/v2/self\_service/request/attributes View Self Service Request Attributes
* GET/v2/self\_service/request/attributes/\{action} View Self Service Request Action Attributes
* POST/v2/service\_account/batch Batch Service Account Details
* POST/v2/service\_account/create Create a new Service Account
* GET/v2/service\_account/item/\{service\_account\_id} Get Service Account details
* POST/v2/service\_account/item/\{service\_account\_id} Update Service Account details
* DELETE/v2/service\_account/item/\{service\_account\_id} Delete Service Account details
* GET/v2/service\_account/item/\{service\_account\_id}/aws/buckets List Available AWS S3 Buckets
* GET/v2/service\_account/item/\{service\_account\_id}/aws/trails/\{region} List Available AWS CloudTrail By Region
* GET/v2/service\_account/item/\{service\_account\_id}/azure/action\_groups List Available Azure Action Groups
* GET/v2/service\_account/item/\{service\_account\_id}/azure/activity\_log\_alerts List Available Azure Activity Log Alerts
* GET/v2/service\_account/item/\{service\_account\_id}/azure/log\_analytics\_workspaces List Available Azure Log Analytics Workspaces
* GET/v2/service\_account/item/\{service\_account\_id}/azure/subscriptions List Available Azure Subscriptions
* GET/v2/service\_account/item/\{service\_account\_id}/compartments List Available OCI Compartments
* GET/v2/service\_account/item/\{service\_account\_id}/credentials\_validation Validate Service Account Credentials
* POST/v2/service\_account/item/\{service\_account\_id}/dry\_run Validate update of Service Account details
* POST/v2/service\_account/item/\{service\_account\_id}/extended\_dry\_run Validate update of Service Account details and check if the Governance Configuration can be accepted by the Cloud/Tool provider
* GET/v2/service\_account/item/\{service\_account\_id}/locations List Available Locations
* GET/v2/service\_account/item/\{service\_account\_id}/resource\_groups List Available Azure Resource Groups
* GET/v2/service\_account/item/\{service\_account\_id}/sync\_status Get Current Sync Status
* POST/v2/service\_account/item/\{service\_account\_id}/sync\_status Trigger refresh of Sync Status
* GET/v2/service\_account/item/\{service\_account\_id}/sync\_status\_history Get Sync Status History
* POST/v2/service\_account/list List Service Accounts
* POST/v2/user\_groups Create UserGroup
* POST/v2/user\_groups/batch User Group Batch
* GET/v2/user\_groups/item/\{group\_id} Get UserGroup
* POST/v2/user\_groups/item/\{group\_id} Update UserGroup
* DELETE/v2/user\_groups/item/\{group\_id} Delete UserGroup
* POST/v2/user\_groups/list User Group List
* POST/compliance\_posture/filters List Compliance Filter
* POST/v1/tag\_baseline/item/\{baseline\_id}/set-state Set state of Tag Baseline Definition
* POST/v1/tag\_posture/snapshot/create Returns a TagPostureSnapshot
