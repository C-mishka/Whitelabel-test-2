---
title: Global Tenant Filter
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
## Introduction

In Test Customer 1, the product pages (i.e. view-only and view-and-transaction page types) display different kinds of data. The **Global Tenant Filter** option allows you to filter the visible data available on certain page views by selecting a specific tenant available in your Test Customer 1 account. One or all tenants can be selected using the Global Tenant Filter depending on the page type, and doing this results in page views updating to display details about the respective tenant(s).

**Account Admins** will have access to all Tenant(s) in the Account by default. **Tenant Admins** or other admins will have access to one or multiple Tenant(s) as per the permissions provided to **Tenant Admin** roles.

## Options available for Global Tenant Filter

For the Global Tenant Filter, you can select from the following options when selecting tenants:

* **Select All:** Select all available Tenants to apply to the page you're viewing.
* **Uni-Select:** Select only one Tenant to apply to the page you're viewing.

## How to use the Global Tenant Filter

In order to use the Global Tenant Filter, navigate to a page view that supports tenant selection and click on the tenant drop-down box in the top right corner of the screen, as shown in the image below:

![](https://files.readme.io/04ca4bd-gtf-acctgov_4.png)

You should see options to select any one tenant that you have permission to access -- plus the ability to select **All**, as the page view supports it (more on this in the sections below).

![](https://files.readme.io/769dbba-gtf-acctgov_5.png)

> 🚧 Note:
>
> Keep in mind that not all users necessarily will have access to the same Tenants. If you notice a difference in which Tenants are appearing as options between different users, please check to ensure the permission settings are the same for both users.

## Global Tenant Filter - Page Types

> 📘 The Global tenant filter is currently not applicable for below pages:
>
> * FinOps dashboard
> * SecOps dashboard
> * Anomaly dashboard
> * Tag governance

### Uni-Select page

For views that allow users to filter the visible and transaction data by selecting ***only one*** available tenant through the Global Tenant Filter option, the following pages are supported:

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Section
      </th>

      <th>
        Page > Sub-page (if applicable)
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        **Governance**
      </td>

      <td>
        Guardrails > Policies
      </td>
    </tr>

    <tr>
      <td>
        **Operations**
      </td>

      <td>
        Automation > Templates\
        Automation > Scripts\
        Automation > Blueprints\
        Activity\
        Monitoring & Alerts
      </td>
    </tr>

    <tr>
      <td>
        **Resource**
      </td>

      <td>
        Inventory\
        Perspectives\
        Locks\
        Tags
      </td>
    </tr>

    <tr>
      <td>
        **Compliance**
      </td>

      <td>
        Standards
      </td>
    </tr>

    <tr>
      <td>
        **Self Service**
      </td>

      <td>
        Catalogs\
        My Orders
      </td>
    </tr>

    <tr>
      <td>
        **Tool Integrations**
      </td>

      <td>
        Log Analytics > Azure Log Analytics
      </td>
    </tr>

    <tr>
      <td>
        **Settings**
      </td>

      <td>
        Account\
        Cloud Accounts\
        Integrated Tools\
        Resource Catalog\
        Roles\
        Tenants\
        Users\
        User Groups
      </td>
    </tr>
  </tbody>
</Table>

### Select All page

For views that allow users to filter the visible data by selecting ***all*** available Tenants through the Global Tenant Filter option, the following pages are supported:

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Section
      </th>

      <th>
        Page > Sub-page (if applicable)
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        **Governance**
      </td>

      <td>
        Account Governance\
        Guardrails > Policies
      </td>
    </tr>

    <tr>
      <td>
        **Operations**
      </td>

      <td>
        Activity\
        Anomaly Detector\
        Monitoring & Alerts\
        Posture\
        Automation > Templates\
        Automation > Scripts\
        Automation > Blueprints
      </td>
    </tr>

    <tr>
      <td>
        **Security**
      </td>

      <td>
        Posture\
        Security Graph
      </td>
    </tr>

    <tr>
      <td>
        **Cost**
      </td>

      <td>
        Posture
      </td>
    </tr>

    <tr>
      <td>
        **Access**
      </td>

      <td>
        Posture
      </td>
    </tr>

    <tr>
      <td>
        **Resource**
      </td>

      <td>
        Inventory\
        Locks\
        Perspectives\
        Posture\
        Tags
      </td>
    </tr>

    <tr>
      <td>
        **Compliance**
      </td>

      <td>
        Posture\
        Standards
      </td>
    </tr>

    <tr>
      <td>
        **Self Service**
      </td>

      <td>
        Catalogs\
        Dashboard\
        My Orders\
        Workspace
      </td>
    </tr>

    <tr>
      <td>
        **Recommendations**
      </td>

      <td>
        Governance Recommendations
      </td>
    </tr>

    <tr>
      <td>
        **Tools Integrations**
      </td>

      <td>
        Log Analytics > Azure Log Analytics\
        Security > Qualys\
        Security > Tenable Nessus
      </td>
    </tr>

    <tr>
      <td>
        **Reports**
      </td>

      <td>
        Global > Cost\
        Global > Compliance\
        Global > Operations\
        Global > Resource\
        Global > Self-service\
        My Report\
        My Schedule\
        Pinned
      </td>
    </tr>

    <tr>
      <td>
        **Settings**
      </td>

      <td>
        Account\
        Audit Log\
        Cloud Accounts\
        Integrated Tools\
        Resource Catalog\
        Roles\
        Tenants\
        Users\
        User Groups
      </td>
    </tr>
  </tbody>
</Table>

> 📘 Note:
>
> The **Multi-Select** option for the Global Tenant Filter is coming soon to provide more flexibility and convenience.
