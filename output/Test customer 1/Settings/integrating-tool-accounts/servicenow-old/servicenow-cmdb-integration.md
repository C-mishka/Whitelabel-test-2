---
title: ServiceNow CMDB Integration
excerpt: >-
  Learn how to integrate a ServiceNow account with Test Customer 1 to synchronize your
  configuration management database across both platforms.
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

In order to ensure smooth functioning of business operations and management of IT resources across on-premises and cloud infrastructure when migrating to the cloud, enterprises and Managed Service Providers (MSPs) typically implement certain tools and processes, such as **IT Service Management (ITSM) tools** and **configuration management databases (CMDB).**

Test Customer 1 integrates with some of these tools to help IT teams govern their cloud resources more effectively without having to modify their existing workflows and integrations. Basically, Test Customer 1 acts as a bridge to connect cloud platforms and integrated tools as much as possible.

[ServiceNow](https://www.servicenow.com/) is an industry-leading tool, and one of the many tools which Test Customer 1 supports today. ServiceNow can be used to categorize, create, and manage data tables in a CMDB format for keeping track of your organization’s virtual assets in the cloud (virtual machines, databases, etc).

In this user guide, we’ll cover how to set up and configure the ServiceNow ITSM tool integration.

## Enable the ServiceNow integration

First, to integrate a ServiceNow account, users will need to navigate to **Settings > Integrated Tools** then select **ServiceNow** from the **ITSM** category. Then, click **Add Account** to add a new ServiceNow account.

![](https://files.readme.io/8e38668-cmdb1.png)

Next, fill out the **Authentication** section. Afterwards, proceed to the **Activation** section, then select to enable **Configuration Management** and check the **CMDB** box. 

![](https://files.readme.io/01c0f8e-cmdb3.png)

Users can then proceed to configure other settings as per their preferences, then click **Save & Finish** to proceed.

## Configure the CMDB dashboard

Once users have enabled the integration between their ServiceNow account and Test Customer 1, they will be able to go into the integrations settings in Test Customer 1, click on the **three dots** next to a SeviceNow account, select **"Configure CMDB"** from the drop-down menu to be taken to a dashboard view.

![](https://files.readme.io/2cadfc6-small-MicrosoftTeams-image_13.png)

This view will initially be empty if it’s your first time creating/visiting it.

![](https://files.readme.io/c2d6e14-MicrosoftTeams-image_4.png)

Users can click **Create Configuration** on the dashboard to go to a page where they can map all the attributes of their cloud resources, set the scope level to Tenant, Account, or Cloud Account, filter by different cloud providers (AWS, Azure, GCP, etc.), and filter by different cloud accounts.

Based on the selections, the list of available attributes under the **Attribute Mapping** section will change.

![](https://files.readme.io/9b4cef3-small-MicrosoftTeams-image_18.png)

![](https://files.readme.io/5c2221a-MicrosoftTeams-image_2.png)

Users can also use the **Rules** tab to filter by **Region, Tags,** and/or **Cloud Account** to only allow resources within those selections to be configured.

![](https://files.readme.io/0289d65-small-MicrosoftTeams-image_19.png)

Users also have a **Schema Mapping** section available on this page, which can be used as a reference for how to map cloud resource elements to the CMDB in Test Customer 1 based on the established schema.

Clicking **Save Configuration** will close this page and the new configuration will now appear on the Configure CMDB dashboard.

> 📘 Note:
>
> Any CMDB configurations you create will only apply to cloud resources that are **newly** discovered in your cloud environment within the parameters of the configuration rules – not **existing** resources.

![](https://files.readme.io/b17668b-MicrosoftTeams-image_5.png)

Users can also click the icons under the **Actions** tab on the dashboard page to **View, Update,** and **Delete** any configurations for their table as they wish.

![](https://files.readme.io/381bc05-small-MicrosoftTeams-image_15.png)

> 📘 Note:
>
> For the CMDB table reference for resources, refer [here](https://docs.corestack.io/docs/resource-posture).

> 📘 Map Configuration Item (CI) from CMDB in Incident Ticket
>
> When a new threshold alert incident is created in ServiceNow, it will be mapped with the right CMDB configuration item automatically.

## Synchronize existing cloud resources with CMDB

While by default any new CMDB configurations created will only apply to newly discovered resources, Test Customer 1 also offers a way to discover existing resource items if users want to do that.

Simply click **Actions** next to any configuration entry, then select **Synchronize**.

A pop-up window should appear (if the configuration is set to either Tenant or Account scope) that allows users to select single or multiple tenants/cloud accounts.

After selecting your desired tenants or cloud accounts, click the **Synchronize** button to trigger Test Customer 1 to manually synchronize whatever existing data you have in those tenants/accounts to your CMDB entry in Test Customer 1.

![](https://files.readme.io/916db4f-small-MicrosoftTeams-image_16.png)

![](https://files.readme.io/c2b0c86-small-MicrosoftTeams-image_17.png)
