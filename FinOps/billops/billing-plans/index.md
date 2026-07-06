---
title: Billing Plans
excerpt: This guide will walk you through setting up Billing Plans in the platform.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: FinOps
---
# Introduction

**Billing Plans** are a feature within BillOps that can be used to manage common billing rules for multiple partners and apply dynamic pricing based on a variety of metrics and filters, allowing users to more easily scale their billing and cost allocation service.

Billing Plans can be used to manage pricing rules based on many different filters, including tenant, cloud account, service, region, charge type, and more. Adjustments can also be applied using Billing Plans, such as markups, discounts, and desired price margins. This provides the flexibility needed to handle various partner agreements with distributors, or between partners and their customers

**Key features include:**

* **Contracted Cost** included as a cost metric
* **Adjustments** like markup, discount, and margin
* **Temporal rule flexibility** (past 37 months up to 3 years ahead)
* **Multi-partner scalability** with rule inheritance and overrides

By following these instructions, you can learn how to efficiently manage and create Billing Plans, including markups, discounts, and cost allocation rules.

<Image align="center" alt="Introduction" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2F5m4xhZgg94Dmx3zS6ZLAUT_doc.png?alt=media&token=c6d0bed4-7fd2-4846-b0c2-1e9896f65460" className="border" />

# View Billing Plans

Let us now see the details that users can view for a billing plans.

### 1. Login to the Platform

You should see a landing page based on your preferences.

### 2. Navigate to "FinOps" in the Menu

First, login to the platform, Then, open the left navigation pane and select **FinOps**.

### 3. Select "BillOps" in the Menu

Next, select **BillOps**.

### 4. Select "Billing Plans" in the Menu

Under BillOps, select **Billing Plans**.

<Image align="center" alt="Select 'Billing Plans' in the Menu" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2Fiq5bFjAETo8N8igBWXr3tx_doc.png?alt=media&token=72e209b8-77d7-43d8-be8d-bbe606ff69ee" className="border" />

### 5. View Billing Configuration Page

The **Billing Configuration** page shows the list of all available Billing Plans. Each Billing Plan contains information about its set markups, discounts, cost allocations, cost metrics, etc.

In the table view containing the available Billing Plans, the following columns and their corresponding values are shown:

* **Billing Plan Name/Description**
* **Version**
* **Plan Status**
* **Processing Status**
* **Cost Before Processing**
* **Cost After Processing**
* and **Actions**.

**Note:** If there are no Billing Plans available, users will see an empty table with a button to add a new Billing Plan.

Under the **Plan Status** column, users can move the slider left/right to enable or disable a Billing Plan.

Under the **Actions** column, users can click ellipses next to a plan and take any of the following actions -- **View, Edit, Clone Plan**, or **Delete Plan**.

Users can use the search box to search for any information related to billing plans. The **ADD+** button can be used to add a customized filter to get a more specific view of the available Billing Plans.

### 6. Add a Billing Plan

To add a new Billing Plan, click **Actions > Add Billing Plan**. This will take users to a new page where they can follow instructions to fill all the required fields and create a new Billing Plan.

For more details about the steps to add a new Billing Plan, check our [Add a Billing Plan] ([https://app.guidde.com/share/playbooks/1kWzwcJk5q74BBvCS73xqz?origin=Y2fNFkKOgeVJJu5VRB8YUi2kVh62](https://app.guidde.com/share/playbooks/1kWzwcJk5q74BBvCS73xqz?origin=Y2fNFkKOgeVJJu5VRB8YUi2kVh62)) user guide.

<Image align="center" alt="Add a Billing Plan" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2F71iNpFQ26eJcTygAr2y4Ge_doc.png?alt=media&token=d705b0c8-c18d-41cf-9f32-a5c334e65dd2" className="border" />

### 7. View Filters

Click the **filter** icon to view or hide the active filters, as well the **ADD+** button for adding custom filters.

<Image align="center" alt="View Filters" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2FrZXjpGC6KEi9pXGtK8TV6m_doc.png?alt=media&token=0c671966-5389-4740-88e4-de6a7293c009" className="border" />

### 8. Adding Custom Filters

Users can click the **ADD+** button to add a custom filter on the **Billing Configuration** page. This helps to view specific details. To add a custom filter, click **ADD+**.

<Image align="center" alt="Adding Custom Filters" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2F4J4ctdBnAryN8NYgZb3ifc_doc.png?alt=media&token=3baecec2-8889-4b0d-b336-4ebd70419d53" className="border" />

### 9. Select an Option for the Custom Filter

After clicking **ADD+**, select an option from the drop-down menu. In this case, select the **From Date** option.

### 10. Click the drop-down for "From Date"

In the **From Date** filter, click the drop-down list, select all relevant options, and then click **Ok**.

<Image align="center" alt="Click the drop-down for 'From Date'" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2FkrPUbxGvM2jDGnSHFX2AYW_doc.png?alt=media&token=6d149692-3e9c-4d9e-bd21-0dd73d84c05e" className="border" />

### 11. Adding Additional Filters

To add more filters, click the **ADD+** button again and repeat the above steps.

### 12. Adding a Billing Plan (if none available)

If there are no Billing Plans available, users will see an empty table with a button to add a new Billing Plan. To add a new Billing Plan, click the button.

<Image align="center" alt="Adding a Billing Plan (if none available)" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2Fct9zGXa3RkFS23qRZjDdQp_doc.png?alt=media&token=0beb7e57-be5d-4edd-8658-08e5d5c9036e" className="border" />

### 13. Removing Filters

To remove a filter, select the **cross** (X) **icon** above the custom filter field.

### 14. Enable/Disable "Plan Status"

Under the **Plan Status** column, select the slider to move it towards the left or right to enable/disable the plan status for a Billing Plan.

<Image align="center" alt="Enable/Disable 'Plan Status'" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2Fhq3ioorB9gDH6Y2NrAhDAv_doc.png?alt=media&token=e2680a73-3247-4793-87b6-d728636675e8" className="border" />

### 15. Confirm Plan Status Changes

While changing the Plan Status of the Billing Plan, a dialog box appears. Users must select either **Yes** or **No** to make or cancel the status update.

<Image align="center" alt="Confirm Plan Status Changes" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2FdgUk4ANqeZKovuURcfwTNa_doc.png?alt=media&token=335af9f7-253d-490f-a308-dd5ff4610e28" className="border" />

### 16. View Billing Plan Details

Under the **Billing Plan Name/Description** column, select a Billing Plan name to view more detailed information on a new page.

<Image align="center" alt="View Billing Plan Details" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2FqML8morqz4pGsR5d9LQDLi_doc.png?alt=media&token=2e934bed-72ca-4c88-8c54-531dce335a84" className="border" />

### 17. Billing Plan Detail Page

The **View Billing Plan Detail** page shows an overview of the selected Billing Plan's details in three tabs -- **Plan Brief, Scope**, and **Pricing Rules**.

<Image align="center" alt="Billing Plan Detail Page" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2Fc3kRWWsPW6DtFXxPUbt6b4_doc.png?alt=media&token=52a87f69-3255-46a5-a5c4-30596ceb15dd" className="border" />

### 18. Plan Brief, Scope, and Pricing Rules

* View the basic details about the plan in the **Plan Brief** tab.
* View the Billing Plan scope details in the **Scope** tab.
* Navigate to the **Pricing Rules** tab to view pricing details.

### 19. View Pricing Rule Details

Under the **Pricing Rule Name/Description** column, select a Pricing Rule name to view further details for it.

<Image align="center" alt="View Pricing Rule Details" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2FjxDjahYdMcjo2XZjW5z8MD_doc.png?alt=media&token=952f056d-41f6-42b6-9d5a-b63324eeadbd" className="border" />

### 20. Pricing Rule Detail Page

View pricing details in **Pricing Rule Detail** page. Users can view the Pricing Rule details in three sections:

* **Basic Plan Detail**
* **Rule Scope**
* **Pricing Adjustment Logic**

### 21. Return to Billing Plan Details Page

Click the back arrow to go back to the **Billing Plan Detail** page.

### 22. Change Pricing Rule Status

In the **Pricing Rules** tab, move the slider under the **Status** column to enable or disable a Pricing Rule.

### 23. Pricing Rule Actions

In the **Pricing Rules** tab, under the **Actions** column, click the ellipses to select one of the following actions:

* **Edit:** Select this option to make changes in the Pricing Rule.
* **Delete Plan:** Select this option to remove a Pricing Rule.

### 24. Edit a Pricing Rule

To make updates to a pricing rule, select the **Edit** option.

### 25. Save Pricing Rule Changes

After making changes in the pricing rule, click **Save Pricing Rule**.

**Note**: To delete a Pricing Rule, click **Actions >** **Delete Plan**. A dialog box appears where the user needs to click either **Yes** or **No**. You can click **Yes** to confirm the deletion of the pricing rule, else click **No**.

### 26. Billing Plan Actions

Users can take action on a Billing Plan from the **Billing Configuration** page. To take an action on a billing plan, under the **Actions** column, click ellipses corresponding to the billing plan on which action needs to be taken.

<Image align="center" alt="Billing Plan Actions" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2F7F97ALHvXC2NQqJ9X67wiW_doc.png?alt=media&token=75b5f17b-bf58-480a-b886-74a6268a7b00" className="border" />

### 27. Select a Billing Plan Action

Users can take any of the following actions on a Billing Plan:

* **View:** Users can select this option to view the Billing Plan details.
* **Edit:** Users can select this option to make changes in the existing Billing Plan.
* **Clone Plan:** Users can select this option to clone an existing Billing Plan. This option is generally helpful for adding a Billing Plan that will have same details as the existing plan, but with minimal changes in information.
* **Delete Plan:** Users can select this option to delete an existing Billing Plan. When a user selects this option, a dialog box appears asking for confirmation to delete the plan. Users can click **Yes** to delete the billing Plan, else they can click **No**.

<Image align="center" alt="Select a Billing Plan Action" border={true} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FwNU6mf8yDRYvnyPE9cpfDe%2FvckfgN5ZeGWGA7yvLX8F5k_doc.png?alt=media&token=c3b9cfa7-7eb4-40f1-9513-4b62c8d4c517" className="border" />

<br />

<Callout icon="📘" theme="info">
  Note that the **Cloud Account** filter has been renamed to **Account**, and the **Cloud Provider** filter has been renamed to **Provider**.

  For example, if you see the dashboard shown in the screenshot below, the **Parameters** > **Filter** section shows the **Provider** filter for which the value selected is **AWS**.

  To add the **Account** filter, users can click **ADD+** and select **Account**. In the drop-down list that appears, users can select all applicable values, and click **Ok**. Details will be displayed in widgets as per the selected filter(s).

  In every widget that is available within a dashboard, users can click the **Filter** icon that appears on the top-right side of the widget and view the pre-defined filters. The **Provider** filter appears as a pre-defined filter. Users can use the **ADD+** option to add custom filters and they have the option to add the **Account** filter from here.

  <Image align="center" border={true} src="https://files.readme.io/5333e1f787a0b933fb818253c65f821ef7188fc3ce294ee6af067ba816cfa7f0-z5.png" className="border" />
</Callout>
