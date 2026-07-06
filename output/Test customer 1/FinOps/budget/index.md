---
title: Budget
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
  uri: FinOps
---
## Introduction to Budget Management

Cloud cost contributes a big portion of the expenses incurred by enterprises. It is important to control these expenses by regularly monitoring the cost incurred by different departments in an enterprise.

Many organizations use different budgeting mechanisms for managing and planning their cloud spend for different teams/departments to run a predictable business.

In comparison to traditional on-premises budgeting, cloud budget management is much more complex due to the variable costs involved with multiple cloud services. Multi-cloud environment makes it even more complex.

The key factor involved in budget planning and forecasting is to remove the surprise factor from the cloud billing and allocate/distribute money efficiently. The bigger opportunity with budget planning and forecasting is about how to effectively use cloud and improve the financial and business predictability.

Cloud budget management consists of four components:

1. **Forecast**: The variable nature of cloud costs, enables you to cut down waste. But at the same time, it requires an efficient forecasting model that can analyze, not only the historical billing data but also derive patterns from these data. Similarly, forecasting is needed for an effective cloud usage and reserved instance planning.
2. **Monitor**: The ability to set budgets and monitor them periodically at multiple levels.
3. **Report**: The actual or forecasted data must be continuously reported and provided to all stakeholders on a periodic basis.
4. **Respond**: When budgets are at risk, automated responses and actions must be available. It will provide flexibility to respond at various budget thresholds.

<Image align="center" width="500px" src="https://files.readme.io/ac28927-Picture6.png" title="Picture6.png" />

## Test Customer 1 Budget Management

Test Customer 1 Budget Management provides flexibility and support for budget forecasting and planning needs of organizations of all sizes and cost centers that span one or more public cloud providers.

Test Customer 1 enables you to define budgets for various departments and control the expenses on cloud within budget. This feature also provides insights in real-time about the budgets configured as the cloud spend constantly changes.

## Navigation

To open _Budget Management_ dashboard, in the left navigation menu, click **Cost** and select the **Budget** option.

You can view the budget rules summary in the _Budget Management_ dashboard. It includes the budget rules created to monitor and control the cloud accounts cost. It also provides the number of budget rules configured and the total number of alerts triggered by the budget rules.

### Filters

The _Budget Management_ dashboard includes following filters to refine and view the budget details.

* **Cloud Provider**: Filters the budget details by cloud providers.
* **Cloud Account**: Filters the budget details by cloud accounts.
* **Currency**: Displays the values in the selected currency.
* **Cloud Account Type**: Filters the budget details by cloud account type.
* **Advanced Filters:** Filters the budget details using advanced options. For example, budget period, budget amount, actual spend, and forecasted spend.

### Download Budget Details

To download configured budgets information displayed in the _Budget Management_ dashboard as .CSV or .PDF file, click _**Download**_ icon.

## Recent Alerts and Insights

The _Recent Alerts & Insights_ section includes details about the most recent alerts triggered by the budget rules configured in the account and the key insights that were derived as part of budget management operations.

To open **Alerts & Insights**, click **View All**.

### Alerts

This tab lists budget rule triggered alerts.

### Insights

This tab lists budget rule details. It provides log of all actions performed with respect to triggered thresholds.

## Sync with Cloud

You can import budgets created in public cloud account to the platform. When a cloud account is onboarded into the platform, all budgets created in the cloud account are imported automatically and listed in the _Budget Management_ dashboard.

Once a cloud account is onboarded, the platform periodically synchronizes the budgets from cloud native experience every 24 hours. You can also synchronize budgets created in cloud provider account on demand.

Click the arrow button in the **Budget Management** dashboard and select **Sync with Cloud**. It will sync cloud account and export budget details into the platform.

> 📘 One-way budget sync
>
> Please note that budget sync from cloud provider accounts is only one-way. Currently, any budgets created in the platform are not synced to your cloud provider experience.

## Dashboard Views

The platform provides multiple views for the **Budget Management** dashboard. You can save the preferred view and preserve settings. For example, the selected filters for respective logins.

### Differences in Cost Data Between Budget and Cost Posture Pages

> 📘 **Note:**
>
> Users may notice some discrepancies in the spend history data when creating a new budget rule and the overall cost data shown on the _Cost Posture_ page. This is due to some differences in how cost data is added up based on the cloud account type and page view.
>
> These differences are explained in more detail below.

#### Posture Page:

* **AWS:**
  * The _Account View_ shows the cost amount associated with a management account excluding the costs associated with any member account(s) (member account costs are shown individually).
  * The _Tenant View_ shows the cost amount(s) associated with onboarded member accounts along with the amount(s) associated with the management account.
  * If the _Cost Report Access_ field is set to None for a particular account (this is done on the **Account Governance** screen), then the linked account cost amount will not be included as part of the cost calculation.
    * If the _Cost Report Access_ field does have some cost value however, then it will be included as part of the cost calculation.
  * The cost amount of management account and onboarded member account is shown with a unique cloud provider account ID and service account ID.

** The **Posture** page shows many views like – _Account View, Tenant View, AWS Organization View, Azure CSP View, Azure EA View, GCP Parent Billing Account View, GCP Billing Account View,_ and _Custom View_. You must select the relevant view to get the correct cost details for a cloud account.

* **GCP:**
  * The **Posture** page shows the cost amount(s) of individual linked accounts in _Account View_ and _Tenant View_.

#### Budget Page:

* **AWS:**
  * The **Budget** page (_Default View_ or _Custom View_) shows the total cost amount(s) of all management and member accounts, together, even if the accounts are not onboarded.
  * There is no account ID shown for the cost amount of management account and onboarded member account, instead only service account ID can be viewed.
  * The cost mismatch issue for AWS will be resolved in a future release.
* **Azure and OCI:**
  * The cost amount(s) shown on the **Budget** page matches with the cost amount(s) shown on the **Posture** page.
* **GCP:**
  * The cost on the **Budget** page is shown together as the sum of Linked Project Cost (shown in _Account View_), Parent Billing Account Cost (shown in _GCP Parent Billing Account View_), and Billing Account Cost (shown in _GCP Billing Account View_).
