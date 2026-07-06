---
title: Dimensions
excerpt: Explore how to effectively manage Dimensions in Test Customer 1.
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

This guide provides a clear, step-by-step approach for adding and configuring dimensions for better cloud account control. The newly introduced Dimensions capability enhances the FinOps platform by enabling users to define custom dimensions for enriched cost visibility, allocation, and business context.  

For example, Dimensions can be used to split charges from one group to another (e.g. Shared Team → Team 1, Team 2), or more clearly map charges to cost centers. Dimensions also come with filtering support, and dynamic processing means that no re-ingestion is required. This feature leverages existing platform dimensions and introduces powerful tools for organizing, analyzing, and allocating cloud costs more effectively. 

**Core features include:**

* **Custom Dimensions:** Create via YAML; define scopes (time/tenant) and use presets like account groups, virtual tags, or service categories.
* **Dimension Groups:** Built with flexible filters and additional attributes to support granular, business-context groupings. 
* **Meta & Hierarchical Dimensions:** Build nested structures to reflect organizational profiles. 
* **Access Control:** RBAC at dimension and individual group levels to manage visibility and editing permissions.  Cost Allocation: Available methods include equal, fixed percentage, and proportional to spend. 

# Viewing Dimensions Page

### 1. Login to the Platform

Login to the platform and you should see a landing page based on your preferences.

### 2. Select "Settings" in the Menu

On the left navigation pane, click the **Settings** menu.

### 3. Select "Dimensions" in the Menu

Select **Dimensions** in the menu. The **Dimensions** page appears.

![Select 'Dimensions' in the Menu](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2FrNnWqiFHLTkAjebadxPpWN_doc.png?alt=media\&token=913cdc1b-63fc-49ec-996a-2b9b86ff95b5)

### 4. View Dimensions Page

In the **Dimensions** page, users can view, create, and manage dimensions. Users can view the details related to dimensions in these columns -- **Name, Type, State, Version, Groups**, and **Actions**.

![View Dimensions Page](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2FhGU2puJessByvUeDDbxNPB_doc.png?alt=media\&token=c64cc276-078d-460a-92d6-4b99165da45c)

### 5. View Dimensions Details

Under the **Name** column, users can click a name to view the dimension details for the selected dimension.

![Change the State](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2FurTf9DvHESPocLuocKeY3z_doc.png?alt=media\&token=b6ab3087-eee3-452a-abed-1adfd8fb5c63)

### 6. Change the State

On the **Dimensions** page, under the **State** column, move the slider towards right to enable a dimension or move the slider towards left to disable a dimension.

### 7. Actions on Dimensions

Under the **Actions** column, users can click the ellipses corresponding to a dimension and take an action. Users can select any of the following action:

* **View:** Select this action to view dimension details.
* **Delete:** Select this action to delete a dimension.

![Actions on Dimensions](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2F3FVtzRo3CTWP8kaRghKL1j_doc.png?alt=media\&token=de1212df-dac1-4400-a7e4-8ccc065e4c99)

### 8. Select "View"

Click the ellipses and select the **View** option to see the current dimension setup.

![Select 'View'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2F77e82FHuapM1u7h7acAdYp_doc.png?alt=media\&token=7cc0c16b-820e-4714-9f91-ec21b5d1c385)

### 9. View Dimension Details

Users can view the dimension related details in two sections -- **Dimension Details** and **Version Configuration**.

To edit the YAML codes, click the edit icon that appears on the top-right corner of each section. Users can now make any changes.

<Callout icon="📘" theme="info">
  **Note:** Account Admins can edit dimensions regardless of who created them.
</Callout>

![View Dimension Details](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2Fs6jpnUWVDgJyLDj7MroJBZ_doc.png?alt=media\&token=a2b53abc-b845-4a9b-a1b2-ffdaad6ee750)

### 10. Close Editing View

Click the cross (**X**) symbol on the top-right corner of the screen to close the editing view

![Close Editing View](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2Fk9mUckz7U2wx8JbWgs3XGR_doc.png?alt=media\&token=0c67f75c-09da-48e0-a804-364810535206)

### 11. Go Back to the Dimensions Page

Users can click the back arrow on the top-left corner of the screen to get back to the Dimensions screen.

![Go Back to the Dimensions Page](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2FdXr342Ao3zZyo5oHef1tJE_doc.png?alt=media\&token=71469035-a5d7-4e49-b5be-ada110be1632)

### 12. Select "Delete"

Select the **Delete** option to remove an existing dimension. A confirmation message appears after the dimension is deleted.

![Select 'Delete'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2F4bjD6B2xaN7P933VNssCwv_doc.png?alt=media\&token=b3e70e0e-8b5e-4115-b72c-85bc22a74157)

# Adding Dimension

Perform the following steps to add a dimension:

### 1. Click "Add Dimension"

To add a new dimension, click **Add Dimension**.

![Click 'Add Dimension'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2F2Ruj5Uwb5mtm5u6VLX9LHR_doc.png?alt=media\&token=b1d59742-5ae1-40e1-8626-03d1d48f158f)

### 2. Add Details/Codes

The **Create Dimension** page appears. In this page, users can add YAML codes in the **Dimension Info** and **Version Configuration** sections.

![Add Details/Codes](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2FxzGnSm9LghFMu7aeYzjscR_doc.png?alt=media\&token=878d7de8-3fa5-4cc1-a380-f14ffe3f6b3b)

### 3. Add Details

Follow the prompt to add details or make changes.

![Add Details](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2Fs9tssJxx4B8kFoTrrd3hPt_doc.png?alt=media\&token=95381b45-b0c6-464c-9138-747d33380d36)

### 4. Click "Save"

After adding details and finalizing the line items, click **Save**.

# Dimension Settings

Perform the following steps to do settings for dimension:

### 1. Click "Settings"

To add settings for dimension, click **Settings**.

![Click 'Settings'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2FhTCgMdfRt4cb9iKaieroBa_doc.png?alt=media\&token=78091433-200a-4cc6-b579-254286c2eeb9)

### 2. Select "Tenant(s)"

In the **Dimension Settings** dialog box, in the **Select Tenant(s)** drop-down list, click to select all tenants and then click **Ok**.

![Select 'Tenant(s)'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2Fx2A6ysR2sQaoKGCfVuPUHy_doc.png?alt=media\&token=487609d1-709f-4815-be42-036ad1a26186)

### 3. Select "Product(s)"

In the **Select Product(s)** drop-down list, click to select all products and then click **Ok**.

![Select 'Product(s)'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2FnnxRNY1FHk4Agmcg3YT8Ew_doc.png?alt=media\&token=bee216a1-4ad5-463b-999c-5dcdb8a64886)

### 4. Add to Mandatory List

Click **Add to Mandatory List** to add the tenants and its corresponding products to the mandatory list. The details added by users appears in the **Tenants and Products** columns.

![Add to Mandatory List](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2FwavN4nsbpudoY3qJPcfhRc_doc.png?alt=media\&token=6ddd8ad5-a8cf-4990-9643-afbc5ca7d5f0)

### 5. Delete Selected

To remove the selected tenants, select the checkbox(es) and click **Delete selected**.

![Delete Selected](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F4dCqpCa6pEhMMnDkvrH5Ju%2FpC3nPqRNUqx6pkt2Y3wDeC_doc.png?alt=media\&token=c8211bd5-21d7-40e7-8dfa-c9f9300ce3cc)

This guide walked you through managing and customizing Dimensions. You learned how to add, configure, and edit dimensions.
