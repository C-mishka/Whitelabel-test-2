---
title: External APIs 4.2 (2305)
excerpt: Released October 4, 2023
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

* POST/governance/account/\{tenant\_id}/cloud\_account/\{cloud\_account\_id}/config\_validation Config Validation Details
* GET/v1/aws-security-hub/\{cloud\_account\_id}/region\_details Get AWS Security Hub Region Validation Results
* POST/v1/user\_preferences/\{user\_id}/subkey/list List all subkeys of user preference filters
* DELETE/v1/user\_preferences/\{user\_id}/value/delete User Preference Delete
* POST/v1/user\_preferences/\{user\_id}/value/get Get details of the user preference
* POST/v1/user\_preferences/\{user\_id}/value/list List all user preference filters
* POST/v1/user\_preferences/\{user\_id}/value/set Create a new user preference filter
* POST/v1/workload-definition/set-state-bulk Set state in Bulk for Workload Definition

## What's Deprecated

### Parameters

#### date\_filter

Currently we are supporting *YYYY-mm-dd* for the *date\_filter* parameter, but this format will be deprecated in the next release (2306). 

Please use the following date filter parameters after the 2306 release:

```Text date filters post-2306
current_month, 
current_month_minus_1,
current_month_minus_2, 
current_month_minus_3, 
current_month_minus_4, 
current_month_minus_5, 
current_month_minus_6, 
current_month_minus_7, 
current_month_minus_8, 
current_month_minus_9, 
current_month_minus_10, 
current_month_minus_11, 
current_month_minus_12
```

### APIs

* PUT /cost/posture/tenant
* PUT /cost/posture/account\_or\_tenant/visibility/cloud\_usage\_summary
* PUT /cost/posture/account\_or\_tenant/visibility/identifier\_wise\_cost
* POST /cost/posture/dashboard\_summary
* PUT /cost/posture/service\_type

## What's Changed

* GET/users/filter-options List Users

  > 📘 Return Type
  >
  > * Add tenants.integrated\_tool\_providers.tool\_accounts.scope//Scope of the Integrated Tool account
  > * Change tenants.cloud\_providers.cloud\_accounts.scope

* GET/v1/runbook/\{tenant\_id}/AWS/document/\{document\_id}/versions/history

  > 📘 Return Type
  >
  > * Add document\_creation\_time
  > * Delete~~created\_date~~

* GET/v1/user/switch\_account/\{master\_account\_id} Get Access Token

  > 📘 Return Type
  >
  > * Add user.master\_account\_id//Master Account ID of the user.
  > * Add user.master\_account\_name//Master Account Name of the user.
  > * Delete~~user.tenant\_master\_id~~//Tenant Master ID of the user.
  > * Delete~~user.tenant\_master\_name~~//Tenant Master Name of the user.

* GET/v1/user\_details Get User session and roles details

  > 📘 Return Type
  >
  > * Add user.master\_account\_id//Master Account ID of the user.
  > * Add user.master\_account\_name//Master Account Name of the user.
  > * Delete~~user.tenant\_master\_id~~//Tenant Master ID of the user.
  > * Delete~~user.tenant\_master\_name~~//Tenant Master Name of the user.
