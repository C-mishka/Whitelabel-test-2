---
title: Audit Log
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

The audit log has records providing information about who has accessed the system and what operations he or she has performed during a given period of time.

Audit logs are useful both for maintaining security and for audit purposes. As part of this function, the administrators can view details about the actions performed by different user(s) in the system.

The administrator can search or filter records by providing specific search parameters and system will display matching records for the search criteria.

### Minimum Requirements

Below role types have access to view the Audit log.

* Tenant admin
* Account admin
* Delegation admin
* Provider admin
* Product admin

## View Audit Log

1. Click **Settings** > Audit **log**.

![](https://files.readme.io/88bc8f4-audit2.png "audit2.png")

The audit log appears.

![](https://files.readme.io/cd196ca-c2.PNG)

### Audit Log Fields

<Table>
  <thead>
    <tr>
      <th>
        **Field**
      </th>

      <th>
        **Description**
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        User
      </td>

      <td>
        User name.
      </td>
    </tr>

    <tr>
      <td>
        Function
      </td>

      <td>
        A single-purpose function (user group) that is attached to events emitted from your cloud infrastructure and services.
      </td>
    </tr>

    <tr>
      <td>
        Action Type
      </td>

      <td>
        Action type code.
      </td>
    </tr>

    <tr>
      <td>
        Action Taken on
      </td>

      <td>
        Action was taken by the user on a specific account (user group name).
      </td>
    </tr>

    <tr>
      <td>
        Date
      </td>

      <td>
        Date of action.
      </td>
    </tr>

    <tr>
      <td>
        IP Address
      </td>

      <td>
        Publicly routed IP addresses mapped to Cloud Server.
      </td>
    </tr>

    <tr>
      <td>
        User Agent
      </td>

      <td>
        User browser agent information
      </td>
    </tr>

    <tr>
      <td>
        Activity
      </td>

      <td>
        Shows below key details:  

        * Users added/deleted to the user group.  
        * Roles assigned/unassigned to the user group.  
        * Tenants added/deleted to the user group.
      </td>
    </tr>
  </tbody>
</Table>

## Filtering Options

To filter audit events, follow the steps. 

1. Click **Filter**. 

2. Select one or more fields (User/Function/Action type/Period) as per the requirement to get granular information.

3. In **Action Type**, you can filter by selecting multiple action types.

4. In **Function**, you can filter by selecting multiple functions.

5. In **User**, you can filter multiple user’s activities.

6. In **Period**, you can filter by daily, weekly, or monthly data.

7. Click **Apply Filters** to display details as per the filters applied.

**Note:** You can click on **Clear Filters** to return to default and complete the Audit log details.

> 📘 Important:
>
> In **Filters > User** the field shows only Active users. However, you can use the **Audit log > Search** option to find the details of an inactive user.

![](https://files.readme.io/7e774cc-c3.PNG)

### Filtering by tenants

In addition to the previously discussed filtering options, users can also filter the Audit Log page view by tenant with the [Global Tenant Filter](https://docs.corestack.io/docs/global-tenant-filter) feature. This feature allows users to select multiple or all tenants, which will update the data visible on screen accordingly (see image below).

For more information on this feature, review the [Global Tenant Filter](https://docs.corestack.io/docs/global-tenant-filter) user guide.

![](https://files.readme.io/9124749-571e523-AL.PNG)
