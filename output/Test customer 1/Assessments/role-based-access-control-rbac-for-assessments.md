---
title: Role-Based Access Control (RBAC) for Assessments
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
  uri: Assessments
---
# Introduction

Roles for Assessments are created based on how a feature functions. In the platform, **Role-Based Access Control (RBAC)** is used to define which roles can perform what functions. That is, which features can be accessed and worked on by which roles.

The table below lists all the features and sub-features, along with roles and access type. **Write access** is available for all the roles available in Assessments, but it’s **Read-Write access** which helps a user to take action or work on a feature.

The table below lists the roles that have Read-Write access. These roles are assigned as per features and its sub-features.

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Feature (Policies)
      </th>

      <th>
        Sub-Features (Sub-policies)
      </th>

      <th>
        Role
      </th>

      <th>
        Access Type
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        **Workload Management**
      </td>

      <td>
        * Create Workload
        * Edit Workload
        * Archive Workload
        * Duplicate Workload
      </td>

      <td>
        * Workload Owner
        * Assessment Approver
      </td>

      <td>
        Read-Write
      </td>
    </tr>

    <tr>
      <td>
        **Workload Contributor**
      </td>

      <td>
        * Edit Workload (Tier Changes)
      </td>

      <td>
        * Workload Member
      </td>

      <td>
        Read-Write
      </td>
    </tr>

    <tr>
      <td>
        **Assessment Management**
      </td>

      <td>
        * Edit Assessment settings > Change Owner/Approver
        * Edit Workload > Change Owner, Change Tier Owner
      </td>

      <td>
        * Account Admin
        * Tenant Admin
      </td>

      <td>
        Read-Write
      </td>
    </tr>

    <tr>
      <td>
        **Assessment Contributor**
      </td>

      <td>
        * Change status of question
        * Change status of Best Practice (BP)
        * Mark as Resolved
        * Mark question as N/A
        * Mark BP as N/A
        * Update answer of BP
        * Change assignee at question level
        * Change owner at control level
        * Change assignee at control level
        * Best Practice Scan
        * Remediations
      </td>

      <td>
        * Workload Owner
        * Assessment Approver
        * Workload Member
      </td>

      <td>
        Read-Write
      </td>
    </tr>

    <tr>
      <td>
        **Assessment Management**
      </td>

      <td>
        * Restart Assessment
        * Start Assessment
        * Edit Assessment settings
        * Clone Assessment
        * Archive Assessment
        * Submit for approval
        * Create Milestone
        * Assessment Scan
        * Change status of question
        * Change status of BP
        * Mark BP as Resolved
        * Mark question as N/A
        * Mark BP as N/A
        * Update answer of BP
        * Change owner at question level
        * Change assignee at question level
        * Change owner at control level
        * Change assignee at control level
        * Best Practice Scan
        * Remediations
      </td>

      <td>
        * Workload Owner
      </td>

      <td>
        Read-Write
      </td>
    </tr>

    <tr>
      <td>
        **Assessment Approver**
      </td>

      <td>
        * Approve Assessment
        * Assessment Scan
        * Mark as Resolved/Open
        * Best Practice Scan
      </td>

      <td>

      </td>

      <td>
        Read-Write
      </td>
    </tr>

    <tr>
      <td>
        * *Milestone  
          Management**
      </td>

      <td>
        * Archive Milestone
        * Export Milestone
      </td>

      <td>
        * Workload Owner
      </td>

      <td>
        Read-Write
      </td>
    </tr>

    <tr>
      <td>
        **Basic Access**
      </td>

      <td>
        * Add Comments
        * Upload Attachments
        * Export Assessment
      </td>

      <td>
        * Account Admin
        * Tenant Admin
        * Workload Owner
        * Assessment Approver
        * Workload Member
        * Assessment Reader
      </td>

      <td>
        Read-Write
      </td>
    </tr>
  </tbody>
</Table>

<Callout icon="📘" theme="info">
  **Note:**

  * If a user does not have access to a cloud account that is already part of a workload, the workload will not be displayed on the Workload page in the UI.
  * If an assessment is created using the same workload, it will not appear on the Assessment page.
  * If an assessment is created via the API using a workload that the user does not have access to, validation is enforced and the creation of the assessment version is not allowed. However, creating workload definitions and assessment definitions via the API is allowed, as this only creates a placeholder.
</Callout>

# Navigation

In the Test Customer 1 application, navigate to **Settings > Roles**. The **Roles & Permissions** screen should be displayed, which allows you to create and manage roles.

# Adding a New Role

A Tenant Admin can create and inherit permissions from an Account Admin. As an Account/Tenant admin, you have the option to create a user group and assign a relevant role to that group. An admin can add/remove users from the group as well.

The following steps need to be performed to add a new role:

1. In the **Roles & Permissions** screen, click **Add New**.

2. Provide the following details to create the role:

   | Field                                 | Description                                                                                                                                                                                                                                                                                                                                                                                         |
   | :------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | **Role Type**                         | Role Types are the ones provided by default for access permissions. As an admin, you can select and clone access policies from these default roles for the role being created.                                                                                                                                                                                                                      |
   | **Role Name**                         | Specify a name for the new role. The Role Name must be unique for each tenant you create one in.                                                                                                                                                                                                                                                                                                    |
   | **Cloud Accounts & Integrated Tools** | Select the cloud accounts and tools from the drop-down list that the new role will be associated with.                                                                                                                                                                                                                                                                                              |
   | **Inventory Elements**                | Select the required inventory elements from the list to be associated with the role.                                                                                                                                                                                                                                                                                                                |
   | **Role Description**                  | Enter a short description of the role being created.                                                                                                                                                                                                                                                                                                                                                |
   | **Quick Actions**                     | A list of access permissions will be populated in this field based on the role type selected. Enable the required access permissions for the role using the checkboxes. Refer to the section [Configuring Access Policies for Custom Roles](https://docs.corestack.io/docs/role-based-access-control-rbac-for-corestack-assessments#configuring-access-policies-for-custom-roles) for more details. |

3. Click **Apply**.  
   A new role will be created and listed in the table.

# Configuring Access Policies for Custom Roles

While creating new roles, you can configure the access permissions for different modules, such as Templates, Blueprints, Environments, etc.

Users have the ability to provide full access or customize the access per role. After completing the fields and selecting the access permissions, users can click the **Apply** button available in the top right-hand side to save the settings.

> 📘 Note:
>
> Click **Provide Full Access** or **Remove All** to enable or disable all the listed access permissions, respectively.

# Managing Existing Roles

You can manage existing roles using the following options:

1. On the **Roles & Permissions** screen, in the **Role Name** column, click the link for a role to view and update the details configured for the role.
2. In the **No. of Users** column, click the link for a role to view the list of users currently assigned this role.
3. In the **Action** column of a custom role, click the **Delete** icon to delete the role.
4. Select the hamburger button (three horizontal bars) and enable or disable the columns to show or hide them from viewing in the table.

# Searching Roles

Use the **Search** box above the Roles & Permissions table to find specific roles from the list. The search option is not case sensitive.

# Change User Properties

As an account/tenant admin, you can change user properties and assign different roles to users.  
To do this, follow the below steps:

1. Click **Settings > Users**.

<Image align="center" border={true} src="https://files.readme.io/7faf0d4-b1.PNG" className="border" />

2. In the **Search** box, type the name of the user and press **Enter**.
3. To change user information, click the **Edit** button. You can change **First Name**, **Last Name**, and **Email Address**.

<Image align="center" border={true} src="https://files.readme.io/156d24a-b2.PNG" className="border" />

4. Click **Apply**.
5. Click **Tenant Roles** to change tenant role.
6. Click the **edit button** and select the tenant you want to apply for the respective user.

<Image align="center" border={true} src="https://files.readme.io/c07a5cf-b3.PNG" className="border" />

7. Click **Apply**.

# User Groups

## Create User Group

As an account/tenant admin, you can create a user group and assign different roles to users.

To do that, follow the below steps:

1. Click **Settings > User Groups**.
2. Click **Create User Group**.
3. In the **User Group Name** box, type the user group name.
4. In the **Select Tenants** box, select the tenant. You can select one or more tenants.
5. In the **Assign Roles (Multiple)** list, click to select the role. You can assign one or more roles.
6. In the **Select Users (Multiple)** list, click to select the user. You can select one or more users.
7. Click **Create**.

<Image align="center" border={true} src="https://files.readme.io/c0c93f2-b4.PNG" className="border" />

The new user group will be displayed in the list.

<Image align="center" border={true} src="https://files.readme.io/3ca195f-b5.PNG" className="border" />

As an account/tenant admin, you can edit or delete a user group.

## Clone User Group

You have the option to create a new user group by leveraging an existing user group’s property. You can edit the cloned user group's properties by modifying the tenants, roles, and users.

1. Click **Settings > User Groups**.
2. To clone an existing user group, click the **Clone** icon.

<Image align="center" border={true} src="https://files.readme.io/e2c3c47-b5.PNG" className="border" />

3. After the user group is cloned, you can modify the below fields:
   * **User Group Name** (by default the user group name appears with _suffix_copy_)
   * **Tenant**
   * **Assign different roles**
   * **User**

<Image align="center" border={true} src="https://files.readme.io/3dc5d8b-b6.PNG" className="border" />

The cloned user group appears in the list. If you do not make any changes, the same properties will apply to the cloned group. You can change the cloned user group name, if you wish.

<Image align="center" border={true} src="https://files.readme.io/b572692-b7.PNG" className="border" />
