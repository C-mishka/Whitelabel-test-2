---
title: Tenant Management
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
  uri: Settings
---
## Overview

You can create multiple tenants within your organization's Test Customer 1 account. All data including the Cloud Accounts, Tools, Templates, Scripts, Jobs etc., are isolated at the tenant level. Multiple users, roles can be created within each tenant and mapped to specific departments within your organization. Account Admin will have access to all the tenants and can switch between tenants to view the relevant information.

## Navigation

Click on the settings ![](RackMultipart20210810-4-1m61hbo_html_19aae6b1bc3f1056.png) icon on the top left of Test Customer 1 and select Tenants from the menu. Tenant Management screen will be displayed. It allows you to create and manage tenants. You can click on Active or Suspended tabs to view the list of tenants that are in active or suspended state correspondingly.

## Creating a New Tenant

The following steps need to be performed to create a new tenant in Test Customer 1.

1. Click on 'Add' ![](RackMultipart20210810-4-1m61hbo_html_ae4e1e3ed17c7be1.png) icon in the Tenant Management screen.
2. Provide the following details to create the tenant.

| **Field**                    | **Description**                                                                                                                                                                                                                                                                                      |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tenant Name**              | Specify a name for the new tenant. Ensure that the tenant's name is unique within an account.                                                                                                                                                                                                        |
| **Description**              | Enter a short description about the tenant being created.                                                                                                                                                                                                                                            |
| **Email Notification**       | Select the notification settings that best meets your requirement. <ol> <li>**Jobs:** Notifications for Scheduled, On-demand job executions can be enabled. </li>  <li> **Cloud Account Configuration:** Notifications for Account Access failures for the cloud account can be enabled. </li> </ol> |
| **Configuration Management** | Select required options from the list to configure corresponding tracking mechanism for the tenant: ITSM Change Management, Change Tracking Reference.                                                                                                                                               |
| **Activity Queue**           | You can configure the activity queues allowed for this tenant. Select required activities from the list and configure its details in the dropdown list shown next to them.                                                                                                                           |

3. Click on Create Tenant button to create the new tenant.

A new tenant will be created and listed in the table.

> 📘 Note
>
> Once the new tenant is created the user will need to re-login to Test Customer 1 to see the changes.

## Adding Administrators

Once a tenant is created, you can add multiple users as administrators to manage the tenant account. To add a new administrator, perform the following steps.

1. Click on the tenant listed in the Tenant Management screen.
2. Click on Administrators tab listed in the right-hand side.
3. Select a user from the drop-down list.
4. Click on the 'Plus' ![](RackMultipart20210810-4-1m61hbo_html_153073fbeda76c95.png) icon to tag the user with the tenant.

## Managing Existing Tenants

You can manage the tenants created by using the below explained options. Select a tenant from the list before performing the following actions.

1. To edit the description provided for a tenant, click on the Edit icon available in the Tenant Info tab listed in the right-hand side.
2. To suspend/reactivate a tenant, click on the Suspend/Reactivate icon available in the Tenant Info tab listed in the right-hand side.
3. To delete a tenant, click on the Delete icon available in the Tenant Info tab listed in the right-hand side.
4. To edit the notification settings configured for a tenant, click on the Edit icon available in the Notification Settings tab listed in the right-hand side.
5. To edit the activity queue settings configured for a tenant, click on the Edit icon available in the Activity Queue Settings tab listed in the right-hand side.
6. To edit the tracking mechanism settings configured for a tenant, click on the Edit icon available in the Configuration Management tab listed in the right-hand side.
7. Click on the Default Roles tab listed in the right-hand side. The default roles tagged for the tenant will be listed.
8. Select the hamburger button (three horizontal bars) and enable or disable the columns to display or hide them for viewing in the table.
