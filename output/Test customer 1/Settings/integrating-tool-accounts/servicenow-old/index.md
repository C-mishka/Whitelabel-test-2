---
title: ServiceNow
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: Settings
---
## Introduction

[ServiceNow](https://www.servicenow.com/) is an industry-leading tool, and one of the many tools which Test Customer 1 supports today. 

ServiceNow can be used to categorize, create, and manage data tables in a CMDB format for keeping track of your organization’s virtual assets in the cloud (virtual machines, databases, etc).

In this user guide, we'll explain how users can integrate their existing ServiceNow account with Test Customer 1.

## Adding ServiceNow Account in Test Customer 1

The following steps need to be performed to integrate a ServiceNow account. 

1. Click the **Settings** icon on the top left of Test Customer 1 and select **Integrate Tools** from the menu. The Integrated Tools screen will be displayed. 
2. Select **ServiceNow** in the left menu under the *ITSM* section. 
3. Click on the **Add New** button. 
4. Provide the following details to add the ServiceNow account:

| Field        | Description                                                                                                                                   |
| :----------- | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| Account Name | Specify a unique name for the ServiceNow account.                                                                                             |
| Description  | Provide a detailed description about the ServiceNow account. It is an optional field.                                                         |
| Environment  | Select the type of environment that will be handled by the ServiceNow account. The options are: Production, Staging, QA, Development and All. |
| Scope        | Select the required boundary to define the area of influence for the ServiceNow account: Account, Private and Tenant.                         |
| Protocol     | Specify the authentication protocol used in your organization. The options are: OAuth 2.0 and Basic Auth.                                     |
| Username     | Specify the username of the ServiceNow account.                                                                                               |
| Password     | Specify the password of the ServiceNow account.                                                                                               |
| Auth URL     | Specify the URL that must be used for accessing ServiceNow.                                                                                   |

5. Click on the **Next** button. 
6. Select the products that must be governed using the ServiceNow account. 
7. Click on the **Next** button. 
8. In **Tools Configuration**, the latest 5 existing ServiceNow requests from the Auth URL that you have provided will be listed as a drop-down in the \_Request Selection \_field.  
9. Select a **Request ID** or specify a new Request ID. The attributes associated with the selected Request ID will be retrieved.   
10. Map these attributes with Test Customer 1 attributes. To make the process simpler, you can click on **SET DEFAULT**. 
11. Click on the **Next** button.

In the following screen, *Action Mapping* and *Status Mapping* from Test Customer 1 to ServiceNow and vice-versa will be performed. 

### Catalog Mapping

The following steps need to be performed in the *Catalog* section of the ServiceNow configuration. 

1. Click on ‘**Add New**’ link. 
2. Select “*Technical Catalog*” in the **Catalog Selection** drop-down to serve Scenario 2 (i.e. Test Customer 1 as a self-service portal). That will be Public Cloud Automation. 
3. Select “*Service Catalog*” in the **Catalog Selection** drop-down to serve Scenario 1 (i.e. ServiceNow as a self-service portal). That will be Network & Infrastructure. 

> 📘 Note:
>
> For Scenario 1, user should configure all the catalogs in ServiceNow manually that are available in Test Customer 1.

### Incident Management

The *Incident Management* section does not have any mandatory fields. The information provided in Configuration will be reflected in ServiceNow as per mapping. 

### Authorization

In this section, select the roles to which the integrated ServiceNow account should be available and click on the **Finish** button. 

### Approver Settings

To make Request Management work through ITSM, you should configure ‘*Set the Approver*’ as ITSM. 

1. Click the **Settings** icon on the top left of Test Customer 1 and select *Account* from the menu. The Account Management screen will be displayed. 
2. Click on the **Identity** tab. 
3. Select *Azure SSO* from the **Auth Type** drop-down list. 
4. Click on **Governance** tab. 
5. Click on “*Modify Settings*” button to edit the settings in the **Self Service Configuration** sub-tab. 
6. Select “*Approval Required*” in the **Method** field. 
7. Select the “*External*” option in the **Category** drop-down list. 
8. Select the “*ITSM*” option in the **Type** drop-down list. 
9. Click on **Save Settings** to save the changes. 

This configuration will enable the orders placed to be sent for approval by an external user – an ITSM user (in ServiceNow). 

### Activity Queue Settings

The Activity Queue settings must be configured for “Self Service” and “Alert”. 

1. Click *Settings* icon on the top left of Test Customer 1 and select Tenants from the menu. Tenant Management screen will be displayed. 
2. Select the required tenant from the list. 
3. Select the Activity Queue Settings tab listed in the right-hand side. 
4. Click on the edit icon. 
5. Enable Alerts checkbox and select the ServiceNow account from the Integrated Tool Account dropdown list.  
6. Enable Self Service checkbox and select the ServiceNow account from the Integrated Tool Account dropdown list.  
7. Click on Apply icon to save the changes.

Alerts should be enabled and configured to get the Incident Management alerts in ServiceNow. 

Self Service should be enabled and configured to make the ITSM request management working.

> 📘 Note:
>
> Please refer to [ServiceNow CMDB Integration](https://docs.corestack.io/v4.1/docs/servicenow-cmdb-integration) to learn more about how to integrate a ServiceNow account with Test Customer 1 to synchronize your configuration management databases.
