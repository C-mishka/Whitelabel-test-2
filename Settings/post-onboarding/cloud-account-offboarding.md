---
title: Cloud Account Offboarding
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

When a cloud account is no longer required for whatever reason, users can feel free to delete it from the platform. After an account is onboarded, it can either be deactivated or deleted from the platform. A deactivated account can either be deleted or activated, and an activated account can also be deleted.  

Refer to the flow chart provided below that explains the user actions that can be taken and the associated account status for each action. 

<Image align="center" className="border" border={true} src="https://files.readme.io/028063f-a1.png" />

* When an account is in the *Inactive* state (for deactivated accounts), data processing is stopped for such accounts, but the data is maintained for a specific period.  
* The **Delete** action moves the data to archived state and the transient or temp data associated to the account will be hard deleted.  

# Cloud Account States and Available Actions

The table below shows various states and user actions that can be taken for an account. 

<Table align={["left","left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Current State
      </th>

      <th>
        User Action (UI)
      </th>

      <th>
        State
      </th>

      <th>
        Additional Details
      </th>

      <th>
        Business Scenarios
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        New
      </td>

      <td>
        Onboard
      </td>

      <td>
        Active
      </td>

      <td>
        Actions (Read/Write/Execute etc.) are allowed in the Cloud Account.
      </td>

      <td>
          N/A
      </td>
    </tr>

    <tr>
      <td>
        Active
      </td>

      <td>
        Deactivate
      </td>

      <td>
        Inactive
      </td>

      <td>
        Inactive state stops processing but maintains the data for a specific period.    

        Users can reactivate the inactive accounts.   

        When a Tenant/Account Master is moved to an Inactive state, then the state of all associated cloud accounts will also be changed to Inactive.   

        Actions (Read/Write/Execute etc.) are **NOT** allowed in the Cloud Account even though users have view access.
      </td>

      <td>
        When users want to pause a cloud account temporarily.   

        Account Master or Tenant is suspended when the POV is complete and waiting for a contract or waiting for renewal.
      </td>
    </tr>

    <tr>
      <td>
        Inactive
      </td>

      <td>
        Activate
      </td>

      <td>
        Active
      </td>

      <td>
        The Activate action will only be available for cloud accounts in an Inactive state.   

        Actions (Read/Write/Execute etc.) are allowed in the Cloud Account.   

        Data backfill will happen based on the product chosen by the user.
      </td>

      <td>
        N/A
      </td>
    </tr>

    <tr>
      <td>
        Active/Inactive
      </td>

      <td>
        Delete
      </td>

      <td>
        Delete
      </td>

      <td>
        The Delete state has two steps:   

        1. Move active data to an archived state.  

        2. Transient/Temp data associated with the account will be hard deleted.
      </td>

      <td>
        When the account is no longer required.
      </td>
    </tr>
  </tbody>
</Table>

# Delete/Deactivate a Cloud Account

Perform the following steps to delete/deactivate a cloud account: 

## Delete

1. Log in to the platform. 
2. On the left navigation pane, go to **Governance > Account Governance > Cloud Accounts**. 
3. On the **Account Governance** dashboard, for an account that needs to be deleted, under the **Actions** column, click the **three dots**, and then click **Delete**. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/69002f6-a2.png" />
4. A dialog box appears with an input field that needs to be filled in. In the input box, type ***Yes*** to continue with deleting the account, and then click **Yes** to confirm, otherwise click **No** to cancel. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/8b0bba8-a3.png" />

## Deactivate

1. Log in to the platform. 
2. On the left navigation pane, go to **Governance > Account Governance > Cloud Accounts.** 
3. For an account that needs to be deactivated, under the Actions column, click the **three dots**, and then click **Deactivate**.  
4. A dialog box appears asking for confirmation. Select **Yes** to deactivate the account, otherwise select **No** to cancel. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/7db9335-a4.png" />

> 📘 Note:
>
> A cloud account that has been deleted **cannot** be recovered.
