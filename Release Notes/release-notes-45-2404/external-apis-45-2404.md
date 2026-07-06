---
title: External APIs 4.5 (2404)
excerpt: Released February 2025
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

1. POST/governance/guardrails/\{tenant\_id}/policies/list List Policies
2. GET/v1/support/freshservice/departments/list List Departments accessible by the user
3. POST/v1/support/freshservice/tickets/create Creates a new FreshService Ticket
4. GET/v1/support/freshservice/tickets/filters Freshservice Ticket Filters
5. GET/v1/support/freshservice/tickets/item/\{ticket\_id} Get FreshService Ticket details
6. POST/v1/support/freshservice/tickets/list List FreshService Tickets
7. GET/v1/waf-frameworks/\{tenant\_id}/framework/\{framework\_id}/sync Sync Framework from AWS or To AWS

## What's Decommissioned

1. GET ~~/governance/guardrails/\{tenant\_id}/policies~~ List Policies

## What's Changed

1. GET/compliance/\{tenant\_id}/visibility List Compliance Visibility

* **Parameter**
  * Add service\_account\_id//ID of the cloud account. This can be fetched from ListCloudAccounts API
  * Delete ~~cloud\_account\_id~~// ID of the cloud account. This can be fetched from ListCloudAccounts API

2. POST/governance/guardrails/\{tenant\_id}/policies Create Policy

* **Parameter**
  * Change CreatePolicyRequest.severity

3. POST/governance/guardrails/\{tenant\_id}/policies/batch Batch Policies

* **Return Type**
  * Change severity (Added Enum)

4. GET/governance/guardrails/\{tenant\_id}/policies/\{policy\_id} Describe Policy

* **Return Type**
  * Change severity

5. PUT/governance/guardrails/\{tenant\_id}/policies/\{policy\_id} Update Policy

* **Parameter**
  * Change UpdatePolicyRequest.severity

6. GET/governance/guardrails/\{tenant\_id}/policy\_jobs/\{job\_id} Describe Policy Job Details

* **Return Type**
  * Add output // Job output details

7. GET/operation/automation/template/\{tenant\_id}/jobs/list List Templates Job

* **Return Type**
  * Add jobs.incident\_reference // Incident reference details

8. POST/operation/automation/templates/\{tenant\_id} Create Template

* **Parameter**
  * Change CreateTemplateRequest.description
  * Change CreateTemplateRequest.type

9. PUT/operation/automation/\{tenant\_id}/templates/\{template\_id} Update Template

* **Parameter**
  * Change CreateTemplateRequest.description
  * Change CreateTemplateRequest.type

10. POST/operation/automation/\{tenant\_id}/templates/\{template\_id}/execute Execute Template

* **Parameter**
  * Add TemplateExecuteRequest.incident\_reference // Incident reference

11. GET/users/profile/\{user\_id} View User Profile

* **Return Type**
  * Add source\_user\_id // source user id
  * Change preferred\_language

12. PUT/users/update/\{user\_id} Update User

* **Parameter**
  * Add UserUpdateRequest.mobile // Mobile number of the user
  * Add UserUpdateRequest.preferred\_language // Preferred language of the user

13. POST/v1/admin/request\_audit/list Returns a list of BackgroundJobs ids

* **Parameter**
  * Change RequestAuditListRequest.sort.column (Added Enum)

14. GET/v1/feature\_requirements/list List Feature requirements

* **Return Type**
  * Change feature (Added Enum)
  * Change providers.mandatory\_dependent\_features
  * Change providers.optional\_dependent\_features
  * Change providers.ondemand\_dependent\_features

15. POST/v1/master\_accounts

* **Parameter**
  * Add CreateMasterAccountRequest.notification\_settings.support\_tool\_account\_id//Integrated Tool for support system

16. GET/v1/master\_accounts/item/\{master\_account\_id} Master Account View

* **Return Type**
  * Add notification\_settings.support\_tool\_account\_id // Integrated Tool for support system

17. PUT/v1/master\_accounts/item/\{master\_account\_id} Master Account Update

* **Parameter**
  * Add MasterAccountDetails.notification\_settings.support\_tool\_account\_id//Integrated Tool for support system
* **Return Type**
  * Add notification\_settings.support\_tool\_account\_id // Integrated Tool for support system

18. GET/v1/products/list List Products

* **Return Type**
  * Change features

19. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/resource\_summary Summarize the tag posture matching the filtering criteria returning resource coverage counts

* **Parameter**
  * Add TagPostureSummaryListRequest.filters.is\_billable // Whether to only return billable/non billable resources)

20. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/cloud\_account/list Returns a list of TagPostureCloudAccountSummary identifiers based on input filters

* **Parameter**
  * Add TagPostureSummaryListRequest.filters.is\_billable // Whether to only return billable/non billable resources)

21. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/summary/resource/list Returns a list of TagPostureResourceSummary identifiers based on input filters

* **Parameter**
  * Add TagPostureSummaryListRequest.filters.is\_billable // Whether to only return billable/non billable resources)

22. POST/v1/tag\_posture/snapshot/item/\{snapshot\_id}/workload\_summary/\{workload\_id}/resource/list Returns a batch of TagPostureWorkloadResourceSummary

* **Parameter**
  * Add TagPostureSummaryListRequest.filters.is\_billable // Whether to only return billable/non billable resources)

23. GET/v1/user/switch\_account/\{master\_account\_id} Switch Master Account

* **Return Type**
  * Change user.preferred\_language

24. GET/v1/user\_details Get User session and roles details

* **Return Type**
  * Change user.preferred\_language

25. DELETE/v1/waf-frameworks/\{tenant\_id}/pillar/delete Framework Pillar Delete

* **Parameter**
  * Add WellArchitectedFrameworkPillarRequest
  * DeleteWellArchitectedFrameworkPillar

26. POST/v1/well-architected-framework/\{tenant\_id}/framework/batch Batch Frameworks

* **Return Type**
  * Add sync\_with\_hyperscaler

27. POST/v1/well-architected-framework/\{tenant\_id}/framework/create Framework Create

* **Parameter**
  * Add WellArchitectedFramework.sync\_with\_hyperscaler

28. POST/v1/well-architected-framework/\{tenant\_id}/framework/update Framework Update

* **Parameter**
  * Add WellArchitectedFramework.sync\_with\_hyperscaler
* **Return Type**
  * Add sync\_with\_hyperscaler

29. POST/v2/audit/auditlog/list Audit List

* **Parameter**
  * Add AuditLogListRequest.filters.master\_account\_id // Filter by master account ids
  * Change AuditLogListRequest.filters.event\_types

30. POST/v2/schedule\_recommendations/list\_resource\_schedule Schedule Recommendations Resource Schedule List

* **Return Type**
  * Delete ~~schedule\_recommendation\_id~~ // Schedule Recommendation ID

31. POST/v2/service\_account/create Create a new Service Account

* **Parameter**
  * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)

32. GET/v2/service\_account/item/\{service\_account\_id} Get Service Account details

* **Return Type**
  * Change onboarded\_features.feature (Added Enum)

33. POST/v2/service\_account/item/\{service\_account\_id} Update Service Account details

* **Parameter**
  * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
* **Return Type**
  * Change onboarded\_features.feature (Added Enum)

34. GET/v2/service\_account/item/\{service\_account\_id}/credentials\_validation Validate Service Account Credentials

* **Return Type**
  * Change onboarded\_features.feature (Added Enum)

35. POST/v2/service\_account/item/\{service\_account\_id}/dry\_run Validate update of Service Account details

* **Parameter**
  * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)

36. POST/v2/service\_account/item/\{service\_account\_id}/extended\_dry\_run Validate update of Service Account details and check if the Governance Configuration can be accepted by the Cloud/Tool provider

* **Parameter**
  * Change ServiceAccountDetails.onboarded\_features.feature (Added Enum)
* **Return Type**
  * Change onboarded\_features.feature (Added Enum)

37. POST/v2/service\_account/list List Service Accounts

* **Parameter**
  * Change ServiceAccountListRequest.filters.onboarded\_any
  * Change ServiceAccountListRequest.filters.onboarded\_all

38. POST/v2/service\_account/summary Summarize Service Accounts

* **Parameter**
  * Change ServiceAccountSummaryRequest.filters.onboarded\_any
  * Change ServiceAccountSummaryRequest.filters.onboarded\_all
