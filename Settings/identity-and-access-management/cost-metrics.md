---
title: Cost Metrics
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
# Introduction

**Role-Based Access Control (RBAC) for Cost Metrics** allows users to authorize who can view certain cost data, including True Cost and margin details, for account-type dashboards.

The platform allows all metrics by default, but users can explicitly deny specific cost metrics by cloud provider account types for roles (system or custom roles) or user groups from a central configuration page.

**Note:** A user is denied access to a cost metric only if all assigned roles for that particular user are denied access to the cost metric and all user groups the user is in are denied access to the cost metric.  

<Image alt="Introduction" align="center" className="border" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FeBKmun4sG6W8YHU2Lr1DJr_doc.png?alt=media&token=9bfdbe8c-2a4b-4d94-ad54-096563099ea6" />

# Accessing RBAC for Cost Metrics

### Navigate to "Settings" in the Menu

On the left navigation pane, click **Settings**.

<Image alt="Navigate to 'Settings' in the Menu" align="center" className="border" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2F4fVb3sYzTQbuQZwBAqPuDr_doc.png?alt=media&token=4d18b5e4-66d4-4e21-8a1a-f773542009dd" />

### Select "Identity and Access Management" in the Menu

Click **Identity and Access Management**.

![Select 'Identity and Access Management' in the Menu](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FpXrm4fJAebVmn2bCn8kYzF_doc.png?alt=media\&token=ae492b37-bef0-440c-aecd-be36f28d73c9)

### Select "Cost Metrics" in the Menu

Click **Cost Metrics**.

In the **Cost Metrics RBAC** page, users can restrict visibility of sensitive cost metric data by configuring access policies for roles and user groups. Users have the option to select tenant and roles, or they can select user groups to make the configuration.

![Select 'Cost Metrics' in the Menu](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2Fg4KMfi2HYr1dP2eg8cAW8q_doc.png?alt=media\&token=9b62ff4c-4436-4d47-88a0-734f0b2c28b6)

# Configuring RBAC for Cost Metrics

### Select a Tenant from the drop-down

In the **Tenant** drop-down list, click to select a tenant. Choosing the correct tenant ensures that your metrics and policies are applied accurately within the right context.

![Select a Tenant from the drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FdWTWTQkosNPys3Z6y7bc5U_doc.png?alt=media\&token=cb257887-5bf5-405b-8b9d-5fa9af515289)

### Select Assign Roles from the drop-down

In the **Assign Roles** drop-down list, click to select all applicable roles and click **Ok**.

![Select Assign Roles from the drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2F77pUKjgbiJxdfs6giwnM21_doc.png?alt=media\&token=e8e05a78-4189-4cdd-8186-30203f3d4f94)

### Select All or Clear in the drop-down

**Note:** You can click **Select All** to choose all options or you can click **Clear** to reset your selection.

![Select All or Clear in the drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FeDTvKsRz4kmrqNhFgheS8g_doc.png?alt=media\&token=adb467d6-d6ac-4d50-81af-ad1f843dfb07)

### Select "Cost Metrics"

The metrics in the **Cost Metrics** drop-down list are grouped by cloud account. To select metrics from the **Cost Metrics** drop-down list, click to select the cloud account and then select all applicable metrics.

![Select 'Cost Metrics'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2Fd4E2LrZGBZah6Kzi7Cu3B5_doc.png?alt=media\&token=7f595b6e-39bb-4b25-bd05-398cd1019d76)

### Confirm Your Selection

Click **Ok** to confirm your selection.

![Confirm Your Selection](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FnL3xSUPoi99iJmEhTgeTJM_doc.png?alt=media\&token=28d9726a-5241-43e8-a0cc-9872a9e63d66)

## Restricting Permissions

### Restrict Permissions for Tenant and Roles

Click **Add** to restrict permissions for the selected tenant and roles. You can now view the table that lists the restricted permissions for cost metrics.

![Restrict Permissions for Tenant and Roles](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FhruNkzi4K6stPEWsfzpt2u_doc.png?alt=media\&token=5572062c-e0da-4463-ab75-f1320a0b8549)

### Alternative Way to Restrict Permission

Users can add permission restrictions for the cost metrics by selecting specific user groups and making the configuration.

![Alternative Way to Restrict Permission](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2F7v4s16C4kQ1oSwrSEYvnLH_doc.png?alt=media\&token=20c3b9c0-c0cc-4517-974c-24ea5d87970e)

### Select User Group(s) from the drop-down

In the **User Group(s)** drop-down list, select all applicable options, and then click **Ok**.

![Select User Group(s) from the drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FkUGbWVB9Xe9PeCtjKSv3eP_doc.png?alt=media\&token=aeef6df2-07f2-43a0-b185-505e321c21cb)

### Select Cost Metrics from the drop-down

In the **Cost Metrics** drop-down list, select applicable cloud accounts and then select cost metrics.

![Select Cost Metrics from the drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2F2d2c3aLajgmRtkN87bikr4_doc.png?alt=media\&token=d4e670f0-ccbe-4771-a2d6-99714bf39aea)

### Confirm Your Selection

Click **Ok** to confirm your selection.

![Confirm  Your Selection](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FkU4P3RWWabYxJXPVtxKdmr_doc.png?alt=media\&token=2c3899ac-d04a-44c2-b750-4936f6918988)

### Click "Add" to Restrict Cost Metrics

Click **Add** to restrict visibility of selected cost metrics data to the selected user groups. You can view the restriction list in the table that appears below.

![Click 'Add' to Restrict Cost Metrics](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FuNFz6R8vnNM2gY5JkLS5Yx_doc.png?alt=media\&token=12467272-cb72-4a9c-86e0-980f40aea527)

## Removing Configurations

### Remove Metric Configuration

To remove a metric access configuration, click **Delete**.

![Remove Metric Configuration](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2F4BbfzyMwK5SJXMcBQ7A4jF_doc.png?alt=media\&token=f3010436-9c58-4b66-9bde-0f1448b2fa12)

### Confirm Deletion

Click **Yes** to confirm the deletion, otherwise click **No** to cancel.

![Confirm Deletion](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FpbmXSTMtP21ZwJyVGZSx5e_doc.png?alt=media\&token=a92d534e-26c0-4187-a7d3-72d5105f7a0b)

## Updating Configurations

### Make Updates in the Configuration

Click **Edit** to make updates in the cost metrics visibility configuration.

![Make Updates in the Configuration](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2F8dG9ggT3DfJVionC7Hf4SW_doc.png?alt=media\&token=6be7cefd-c935-4ca6-9649-a355e8a0d4aa)

### Make Updates and Proceed

The **Edit** dialog box appears and it shows the details that were selected earlier. You can make the relevant changes and proceed.

![Make Updates and Proceed](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2Fm3296aM1n7ZbYQ47ugn7vW_doc.png?alt=media\&token=8255a4a3-0716-45da-b9a7-7e2e718cd19f)

### Select User Groups

For example, select an additional user group and then click **Ok**.

![Select User Groups](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FcjfsJ7yDY7amtGJivqybyw_doc.png?alt=media\&token=b7fb7e4e-d800-4249-9ae9-19bcc77cd8d2)

### Apply Changes

Click **Update** to apply the changes.

![Apply Changes](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2Fv6aD17L9oojqB1tbFBqbh4_doc.png?alt=media\&token=e6fae483-97c7-43b2-b1a2-6d7f3d179ae0)

## Change & Rearrange Columns

### Open "Table Column Selector"

Click the **wheel** icon at the bottom-right side of the screen to open the **Table Column Selector** dialog box. To hide a column from appearing in the table, clear the check box corresponding to the column name and then click **Save**. To bring back that column in the table, select that column name and save the changes.

![Open 'Table Column Selector'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FtEbZ6EfLYCBSp3dVwLBWGe_doc.png?alt=media\&token=2b99d4f4-05cf-4ac7-82e6-419d08c793a2)

### Rearrange Columns

Drag and drop the column names to rearrange them in the table view as per your requirement.

![Rearrange Columns](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F27hncF7AKuyZpxxS2iukDy%2FcAHdLbcWHDkJHTd6Zx1A3s_doc.png?alt=media\&token=fb5c12b3-dee5-4769-ba9b-6f53f0098797)

By leveraging the RBAC for Cost Metrics feature, you can enhance data security and streamline access management. This guide empowers you to configure permissions effectively, ensuring that your sensitive cost data is visible only to authorized users, ultimately enhancing your organization's financial oversight and compliance.
