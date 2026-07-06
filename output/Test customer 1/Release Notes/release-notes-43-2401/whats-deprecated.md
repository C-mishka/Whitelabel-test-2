---
title: External APIs 4.3 (2401) - What's Deprecated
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

## What's Deprecated

* POST~~/alerts/\{tenant\_id}/post\_configure/\{cloud\_account\_id}/create\_alert\_configuration~~ Create Alert Configuration Post On-Boarding
* DELETE~~/alerts/\{tenant\_id}/post\_configure/\{cloud\_account\_id}/delete\_configuration~~ Delete Alert Configuration Post On-Boarding
* GET~~/alerts/\{tenant\_id}/post\_configure/\{cloud\_account\_id}/get\_configurations~~ Get Alert Configurations Post On-Boarding
* PUT~~/alerts/\{tenant\_id}/post\_configure/\{cloud\_account\_id}/update\_notification\_settings~~ Update Alert Notification Settings Post On-Boarding
* GET~~/compliance/\{tenant\_id}/compliance\_control\_mapping/compliance\_assessment\_summary~~ ComplianceControl Mapping Report
* GET~~/compliance/\{tenant\_id}/compliance\_standards/\{cloud\_account\_id}/get\_configurations~~ List Compliance Configurations
* PUT~~/cost/cost\_savings/accounts~~ List Cost Savings Account Summary
* PUT~~/cost/cost\_savings/tenants~~ List Cost Savings Tenant Summary
* POST~~/governance/account/cloud\_accounts~~ List Cloud Accounts
* PUT~~/governance/account/monitoring~~ Update Frequency of Metric Data Collection
* PUT~~/governance/account/\{tenant\_id}/cloud\_account/\{cloud\_account\_id}/update\_policy\_engine~~ Updating Policy Engine
* POST~~/governance/account/\{tenant\_id}/create/cloud\_accounts~~ On-board Cloud Accounts
* DELETE~~/governance/account/\{tenant\_id}/delete/\{cloud\_account\_id}~~ Delete Cloud Account
* GET~~/governance/account/\{tenant\_id}/get/cloud\_accounts~~ List Cloud Accounts
* GET~~/governance/account/\{tenant\_id}/get/list\_customers~~ List Customers
* GET~~/governance/account/\{tenant\_id}/get/\{cloud\_account\_id}~~ Describe Cloud Account
* GET~~/governance/account/\{tenant\_id}/get/\{cloud\_account\_id}/list\_child\_accounts~~ List Child Accounts
* GET~~/governance/account/\{tenant\_id}/monitoring/\{cloud\_account\_id}/get\_metric\_configuration~~ Metric Sync Frequency Summary
* PUT~~/governance/account/\{tenant\_id}/update/\{cloud\_account\_id}~~ Update Cloud Account
* PUT~~/governance/account/\{tenant\_id}/update/\{parent\_account\_id}/onboard\_csp\_subscription~~ On-Boarding CSP Subscription
* POST~~/operations/anomaly\_detector/activity\_insights/\{tenant\_id}/list~~ List Anomaly Activity Insights
* GET~~/operations/anomaly\_detector/activity\_insights/\{tenant\_id}/list\_category~~ List Activity Insights by Category
* GET~~/operations/anomaly\_detector/activity\_insights/\{tenant\_id}/list\_user~~ List Activity Insights by User
* POST~~/operations/anomaly\_detector/metric\_anomalies/\{tenant\_id}/list~~ List Metric Anomalies
* GET~~/operations/anomaly\_detector/metric\_anomalies/\{tenant\_id}/list\_category~~ List Metric Anomalies Category
* GET~~/operations/anomaly\_detector/metric\_anomalies/\{tenant\_id}/list\_cloud\_account~~ List Metric Anomalies by Cloud Account
* POST~~/operations/anomaly\_detector/recommendations/\{tenant\_id}/list~~ List Anomalies Recommendation
* GET~~/operations/anomaly\_detector/recommendations/\{tenant\_id}/list\_impacted\_resources~~ List Anomalies Impacted Resources
* POST~~/operations/anomaly\_detector/recommendations/\{tenant\_id}/resolve~~ Resolve Anomalies Recommendations
* POST~~/resource/business\_applications/applications/\{tenant\_id}/create~~ Create Application in Business Application
* DELETE~~/resource/business\_applications/applications/\{tenant\_id}/delete/\{application\_id}~~ Delete Application in Business Application
* GET~~/resource/business\_applications/applications/\{tenant\_id}/get/\{application\_id}~~ View Application in Business Application
* GET~~/resource/business\_applications/applications/\{tenant\_id}/list~~ List Business Applications
* PUT~~/resource/business\_applications/applications/\{tenant\_id}/update/\{application\_id}~~ Update Application in Business Application
* GET~~/resource/inventory/\{tenant\_id}/rediscover~~ Inventory Trigger Re-discovery
* POST~~/resource/tags/get\_tag\_keys~~ List Tags from Resources
* POST~~/resource/tags/\{tenant\_id}/get\_tenant\_resources~~ List Resources Tags Filter
* GET~~/resource/tags/\{tenant\_id}/list\_tag\_config\_rules~~ List Resource Tag Config Rules
* POST~~/resource/tags/\{tenant\_id}/tag\_config\_rule~~ Create Resource Tag Config Rule
* DELETE~~/resource/tags/\{tenant\_id}/tag\_config\_rule~~ Delete Resource Tag Config Rule
* POST~~/resources/business\_applications/application\_group/create/\{tenant\_id}~~ Create Application Group in Business Application
* GET~~/resources/business\_applications/application\_group/list/\{tenant\_id}~~ List Application Group in Business Application
* DELETE~~/resources/business\_applications/application\_group/\{tenant\_id}/delete/\{application\_group\_id}~~ Delete Application Group in Business Application
* GET~~/resources/business\_applications/application\_group/\{tenant\_id}/get/\{application\_group\_id}~~ View Application Group in Business Application
* PUT~~/resources/business\_applications/application\_group/\{tenant\_id}/update/\{application\_group\_id}~~ Update Application Group in Business Application
* POST~~/resources/business\_applications/cost\_center/create/\{tenant\_id}~~ Create Cost Center in Business Application
* GET~~/resources/business\_applications/cost\_center/list/\{tenant\_id}~~ List Cost Center in Business Application
* DELETE~~/resources/business\_applications/cost\_center/\{tenant\_id}/delete/\{cost\_center\_id}~~ Delete Cost Center in Business Application
* GET~~/resources/business\_applications/cost\_center/\{tenant\_id}/get/\{cost\_center\_id}~~ View Cost Center in Business Application
* PUT~~/resources/business\_applications/cost\_center/\{tenant\_id}/update/\{cost\_center\_id}~~ Update Cost Center in Business Application
* POST~~/resources/business\_applications/environment/create/\{tenant\_id}~~ Create Environment in Business Application
* GET~~/resources/business\_applications/environment/list/\{tenant\_id}~~ List Environment in Business Application
* DELETE~~/resources/business\_applications/environment/\{tenant\_id}/delete/\{environment\_id}~~ Delete Environment in Business Application
* GET~~/resources/business\_applications/environment/\{tenant\_id}/get/\{environment\_id}~~ View Environment in Business Application
* PUT~~/resources/business\_applications/environment/\{tenant\_id}/update/\{environment\_id}~~ Update Environment in Business Application
* POST~~/resources/business\_applications/tag\_pattern/create/\{tenant\_id}~~ Create Tag Pattern in Business Application
* GET~~/resources/business\_applications/tag\_pattern/list/\{tenant\_id}/~~ List Tag Pattern in Business Application
* DELETE~~/resources/business\_applications/tag\_pattern/\{tenant\_id}/delete/\{tagpattern\_id}~~ Delete Tag Pattern in Business Application
* GET~~/resources/business\_applications/tag\_pattern/\{tenant\_id}/get/\{tagpattern\_id}~~ View Tag Pattern in Business Application
* PUT~~/resources/business\_applications/tag\_pattern/\{tenant\_id}/update/\{tagpattern\_id}~~ Update Tag Pattern in Business Application
* POST~~/user\_groups/summary/batch~~ User Group Batch
* POST~~/usergroups/create~~ Create UserGroup
* GET~~/usergroups/list~~ List User groups
* GET~~/usergroups/view/\{group\_id}~~ Describe UserGroup
* GET~~/users/product-bundles~~ List Product Bundles and Role Types
* POST~~/v1/aws-security-hub/configuration~~ Update AWS Security Hub Configuration
* GET~~/v1/aws-security-hub/\{cloud\_account\_id}/configuration~~ Get AWS Security Hub Configuration
* GET~~/v1/aws-security-hub/\{cloud\_account\_id}/permission\_validation/check~~ Get AWS Security Hub Permission Validation Results
* GET~~/v1/aws-security-hub/\{cloud\_account\_id}/permission\_validation/start~~ Trigger AWS Security Hub Permission Validation
* GET~~/v1/aws-security-hub/\{cloud\_account\_id}/sync~~ Get AWS Security Hub Sync Details
* PUT~~/v1/background\_job/activation~~ Sets the next activation time for the Background Job
* POST~~/v1/background\_job/batch~~ Returns a batch of BackgroundJobs
* PUT~~/v1/background\_job/cancel~~ Requests the cancellation of a job
* PUT~~/v1/background\_job/invalidation~~
* POST~~/v1/background\_job/list~~ Returns a list of BackgroundJobs ids
* POST~~/v1/background\_job/log~~ Returns a batch of log entries for BackgroundJob
* POST~~/v1/background\_job/logger/set-level~~ Sets the level of a logger
* POST~~/v1/background\_job/loggers~~ Returns a list of BackgroundJobs threads
* PUT~~/v1/background\_job/priority~~ Sets the priority on Background Job
* POST~~/v1/background\_job/queue~~ Queues a Background Job
* POST~~/v1/background\_job/stats~~ Returns statistics about the selected executors
* POST~~/v1/background\_job/threads~~ Returns a list of BackgroundJobs threads
* POST~~/v1/chatbot~~ Get Chat Bot Response Model
* GET~~/v1/custom\_tags/cloud\_account/\{cloud\_account\_id}~~ List CustomTags by Cloud Account
* POST~~/v1/custom\_tags/cloud\_account/\{cloud\_account\_id}~~ Set CustomTags by Cloud Account
* DELETE~~/v1/custom\_tags/cloud\_account/\{cloud\_account\_id}~~ Delete CustomTags by Cloud Account
* POST~~/v1/integrations/servicenow/cmdb\_sync/trigger~~ Trigger CMDB sync
* GET~~/v1/security/notification/\{cloud\_account\_id}/\{sub\_category}~~ Get Security Notification Configuration
* POST~~/v1/security/notification/\{cloud\_account\_id}/\{sub\_category}~~ Update Security Notification Configuration
* GET~~/compliance\_posture/filters~~ List Compliance Filter
* POST~~/governance/account/\{tenant\_id}/validate\_summary~~ Validate Cloud Account Auth Credentials
* GET~~/v1/tag\_baseline/item/\{baseline\_id}/set-state~~ Set state of Tag Baseline Definition
* GET~~/v1/tag\_posture/snapshot/create~~ Returns a TagPostureSnapshot
