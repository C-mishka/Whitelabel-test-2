---
title: GitHub - Proactive Governance Scanner
excerpt: >-
  This user guide will take you through configuring the proactive governance
  scanner in Test Customer 1.
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: Settings
---
# Introduction

The Proactive Governance Policy Scanner is a governance and compliance solution designed to enforce best practices, security controls, and operational standards during resource provisioning across cloud environments (AWS and Azure). Its goal is to ensure that resources are deployed securely, cost-effectively, and in alignment with organizational policies before provisioning occurs.

# Onboard a GitHub Account

Perform the following steps to onboard a GitHub account for proactive governance scanner:

### 1. Click Settings

On the left navigation pane, click **Settings**.

### 2. Select "Integrate Tools"

Click to select **Integrate Tools**.

<Image alt="Select 'Integrate Tools'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2F8oQNsKgBwd6SALHVmR7yNe_doc.png?alt=media&token=1ebf461f-bb45-41fa-bad6-8a6239554153" />

### 3. Alternative Tool Onboarding Step

Alternatively, to onboard a GitHub tool account, on the left navigation pane, click **Governance, Account Governance**, and then click **Tools**.

<Image alt="Alternative Tool Onboarding Step" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2FcySRfQn72ZCcRQc2ZtBvxA_doc.png?alt=media&token=39bf22c4-4d72-4399-97d0-0e4a88cebda9" />

### 4. Click "Onboard Now"

To begin onboarding a new tool integration account, click **Onboard Now**. After this step, the onboarding steps are same irrespective of where you started the tool account onboarding.

<Image alt="Click 'Onboard Now'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2Fw3gYNP99iaWgogzg2myb4E_doc.png?alt=media&token=9a60e8c0-8f3f-4c09-a285-3b7a2979c2ed" />

### 5. Click "Add New"

To start adding a new GitHub tool account, in the **Source Code Management** box, click **Add New**.

<Image alt="Click 'Add New'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2Fodivu6TKJVLHpFEQVn5MJr_doc.png?alt=media&token=f7f4a3e6-0fdf-4f34-9fec-906174e10a1a" />

### 6. Select Tool Account Scope

In the **Prerequisites** step, in the **Select Tool Account Scope** field, select either **Tenant** or **Account**.

* **Tenant:** If you select this option, then the tool account will only be available in the tenant it's onboarded to.
* **Account:** If you select this option, then the tool account will be available in all tenants under your platform account.

### 7. Proceed to Next Step

Click **Next** to continue to the next step.

### 8. Select Authentication Protocol

In the **Select Authentication Protocol** field, select either **Personal Access Token** or **GitHub App**.

* **Personal Access Token:** This is a secure method used in GitHub integrations to authenticate API requests by replacing your password with a token.
* **GitHub App:** This method uses a GitHub App to interact with the API on behalf of a user or an organization.

<Image alt="Select Authentication Protocol" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2FnqXZGQtxqwmEGh2TGvBjUZ_doc.png?alt=media&token=dcc1c40d-0f6c-4874-95ff-356bb58f05f7" />

### 9. Select "Personal Access Token"

If you select **Personal Access Token**, then fill the following fields and click **Save & Validate**.

* **Organization Name**
* **Auth URL**
* **Personal Access Token**

<Image alt="Select 'Personal Access Token'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2Fp6JbXgYXxPRaZY6H9g94Qm_doc.png?alt=media&token=43c1d05b-6538-4cae-ade3-e9c992e90481" />

### 10. Select "GitHub App"

If you select the option **GitHub App**, then fill the following fields and then click **Save & Validate**.

* **Organization Name**
* **GitHub App ID**
* **Installation ID**
* **Auth URL**
* **Upload Credentials File (PEM):** In this field, users can click **Select File** and then choose a file to upload it.

<Image alt="Select 'GitHub App'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2F63WncHRhd2nSrFpgSH4eZf_doc.png?alt=media&token=8f1e89a0-4fe9-4e99-9172-e51adb385aee" />

### 11. Click "Next"

After filling all the details, click **Next** to proceed to the **Basic Settings** step.

### 12. Update "Additional Account Details" Section

In the **Account Name** box, you can update the account name and in the **Description** text box, type the account details.

<Image alt="Update 'Additional Account Details' Section" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2Ft9tVPbJ2vGsypf8iaJ6o21_doc.png?alt=media&token=ff05f599-df93-468a-9f69-ba0d4afb9214" />

### 13. Select "Governance Scanner"

Click to select **Governance Scanner** to enable scanner settings. The **Governance Scanner** automatically analyzes configuration files related to cloud resource provisioning, such as Terraform, in every pull request (PR). It evaluates the changes against predefined rules and guardrails, ensuring compliance and governance. A detailed comment is then posted directly in the pull request, summarizing both compliance issues and cost insights. This helps teams make informed decisions before deploying infrastructure.

<Image alt="Select 'Governance Scanner'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2FfJwHAc3aix1d8MZT4g97jL_doc.png?alt=media&token=29598657-e45e-4229-af67-8e173cbee5d6" />

### 14. Select "Privacy Policy"

Select the **Privacy Policy** checkbox.

### 15. Continue to Next Step

Click **Next** to move forward in the tool account onboarding process.

### 16. Advanced Settings (Optional Step)

The **Advanced Settings** step is an optional step and based on need, users can make the relevant configuration in this step. In this step, users can make Governance Scanner Configuration and can add custom tags. If no configuration needs to be made, then users can skip this step and click **Finish** to complete the tool onboarding.

### 17. Click "Configure"

To configure governance scanner, in the **Advanced Settings** step, in the **Governance Scanner Configuration** section, click **Configure**.

<Image alt="Click 'Configure'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2Fez5EPCmf5yvTWBQGxHRXn6_doc.png?alt=media&token=ff5737e2-4166-485b-a1cf-7776df090354" />

### 18. Select "GitHub Repositories"

In the **Tools Configuration** page, in the **GitHub Repositories** drop-down list, select the applicable repositories for the governance scanner and then click **Ok**.

<Image alt="Select 'GitHub Repositories'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2Fd2awqijbffucQs416PvopJ_doc.png?alt=media&token=2774a042-efc0-4284-9642-bb392ba04824" />

### 19. Enable Auto-Provisioning

Click **Enable Auto-Provisioning** to automatically scan pull requests when they are created. The auto-provisioning option helps to execute all relevant actions as per the details provided in the Terraform file in GitHub pull requests. Therefore, when the Terraform files are executed, resources are deployed in cloud accounts accordingly. When the scanner rules are run on the Terraform files and if any violations are found, they are reported in GitHub. If AWS EC2, AWS RDS, and Azure virtual machines have some associated cost, then users will be able to view the cost details in GitHub pull requests.

<Image alt="Enable Auto-Provisioning" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2Fnb3PwR3wZyQx7eRECRzTpD_doc.png?alt=media&token=5619888e-f0ab-4818-b553-0870a7eed400" />

### 20. Scanner Rules

The **Scanner Rules** table shows the list of governance scanners. All the pull requests are scanned as per these scanners and violations are reported back in GitHub. Users can also use the **search** box to search for any specific scanner rules.

<Image alt="Scanner Rules" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2F2FmU8ah3pYx1QSC45QF1nN_doc.png?alt=media&token=851bd04e-8e5f-45ba-bec3-48ec2734ca56" />

### 21. Example of GitHub PR

For example, refer to this pull request (PR) in GitHub. This pull request clearly shows the expected values and the violated values. The violation details are reported here in GitHub after the scanner rules are run.

<Image alt="Example of GitHub PR" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2F1yXpEej9nCZggy848KKmZk_doc.png?alt=media&token=efe428aa-7c93-46ee-a878-478d8a473394" />

### 22. Enable/Disable Scanner Rules

Under the **Rule Status** column, users can move the slider towards left or right to enable/disable a scanner rule.

<Image alt="Enable/Disable Scanner Rules" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2FrrKqdpj6ZhBRijBwftneuP_doc.png?alt=media&token=1dafc929-cb50-4222-9a21-4ed74afb2e36" />

### 23. Disable Rule

For example, disable a scanner rule that will not be scanned for.

<Image alt="Disable Rule" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2F64vB6nH4aaLhXkHFo4FZdH_doc.png?alt=media&token=246a8dc3-550b-4d9a-ade5-bc50a4dd97ce" />

### 24. Update Attributes

Click the **pencil** icon to modify attribute for a rule.

<Image alt="Update Attributes" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2FuFhhXmKzmmZbdwyKFrdELn_doc.png?alt=media&token=46541a45-9851-4398-8b06-263632f2c121" />

### 25. Save Changes

In the dialog box that appears, make the updates and click **Save** to apply the changes.

<Image alt="Save Changes" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2FbwtYAVBsoh8Pzg2LHL7jse_doc.png?alt=media&token=350da4a8-ce4a-4078-a84d-4f6731c0ec9e" />

### 26. Update Attributes

Click the **pencil** icon to update additional values for any scanner rule. The scanner rules follow the attributes that are set and any deviation in values are reported back in GitHub.

<Image alt="Update Attributes" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2F7zSkGsE5ZYXrkEbhHSma3s_doc.png?alt=media&token=6ec622a7-5b24-4cd8-943d-f9d881d6daed" />

### 27. Click "Save & Apply"

Click **Save & Apply** to save the configuration.

<Image alt="Click 'Save & Apply'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2F3SAQaXA8zs8Mdc7Vc2Zn54_doc.png?alt=media&token=ec0b7199-f765-4d9a-820c-b13e9f43c841" />

### 28. Add Custom Tags

To add custom tags, in the **Key** box, type the tag key and in the **Value** box, type the tag value. After this, click **Add Tag**. The custom tag is added and it appears below. 

To remove a custom tag, just click the cross (**X**) symbol.

<Image alt="Add Custom Tags" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2FnjRgfwJ3tnAyMDtm8tKpLC_doc.png?alt=media&token=6dfb5d68-7eeb-4b1f-9536-3dd3fdc46fd3" />

### 29. Click "Finish"

To complete the tool account onboarding, click **Finish**.

# View Tool Account

The new GitHub tool account is displayed on the **Integrated Tools** page. Users can view the tool account details in these columns -- **Tool Account Name, Scope, Account Status, Credential Status, Product List, Onboarded By, Onboarded Date,** and **Actions**.

<Image alt="View Tool Account" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2F7QazKKikCpsjhg73mQWmHW_doc.png?alt=media&token=b8151f48-4811-40ae-aa00-77781a4fd37c" />

The top cards on the Integrated Tool page shows -- **Active and Governed Accounts, Accounts with Invalid Credentials**, and **Deactivated Accounts**.

Users can click the **Filter** icon to show or hide the **ADD+** custom filter and apply it to view specific accounts.

<Image alt="Apply Filter" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2Fr1X1sv4vEboNuyH76FmQSp_doc.png?alt=media&token=fa36662d-5b9d-4d6c-be89-37e5a7ba619f" />

Users can use the **search** box to search for any tool account and they can click the **download** icon to download the tool account details.

## Source Code Management

If you need to look at your existing GitHub tool account, then on the **Integrated Tools** page, on the left navigation pane, click **Source Code Management** and then click **GitHub**.

<Image alt="Source Code Management" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2FjDhVEJUKnQRuF5Ejsy7yi2_doc.png?alt=media&token=59f94c12-ab46-49fc-8e12-181c046a8fbb" />

# Actions on GitHub Tool Account

Under the **Actions** column, click the ellipses corresponding to a GitHub tool account and take any of the following actions:

* View
* Edit
* Deactivate
* Delete

<Image alt="Actions on GitHub Tool Account" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2FdVLeGFKBuugzauRCYjgLSt_doc.png?alt=media&token=0e31e3d7-cca1-45a2-bef0-1ecaf3e36934" />

## View Tool Account Details

Click the ellipses and select **View** to view the tool account details.

### View Details Tab

The **Tool Account Summary** page shows two tabs --- **Details** and **Governance Scanner**. The **Details** tab shows details in these sections -- **Cloud Account Details, Credentials**, and **Basic Settings**.

<Image alt="View Details Tab" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2FhVXS441mhuKQYyTHrgDHnn%2FevRPJVycsbQxxQcmMqZDWj_doc.png?alt=media&token=7e4b0d9b-d6ed-41e8-abce-0cf3454f6e1c" />

### View Governance Scanner Tab

The **Governance Scanner** tab shows details in these sections -- **Applicable GitHub Repositories, Auto-Provisioning**, and **Scanner Rules**.

## Edit Tool Account Details

Click the ellipses and select **Edit** to make changes to the tool account details.

### Make Updates & Finish

You can make the relevant updates and click **Finish** to save the updates.

<Callout icon="📘" theme="info">
  **Note:** Use the **Next** button to navigate between steps and make the updates.
</Callout>

## Deactivate Tool Account

To deactivate a tool account, click the ellipses and select **Deactivate**. A dialog box appears and you can click **Yes** to deactivate the tool account, else you can click **No**.

## Delete Tool Account

To delete a tool account, click the ellipses and select **Delete**. A dialog box appears and you can click **Yes** to delete the tool account, else you can click **No**.

<br />
