---
title: JIRA Service Management Tool Account Validate Details and Configure Project(s)
excerpt: >-
  This guide will walk you through the essential steps to validate details and
  configure projects in JIRA Service Management tool.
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

Follow these engaging instructions to efficiently navigate through the necessary settings for incident management and go through various options.

The integration of the platform with Jira Service Management streamlines your IT operations, providing a cohesive experience for managing incidents and changes across platforms. 

**Key Features:** 

* **Jira Account Onboarding:** Seamlessly connect your Jira Service Management accounts to the platform, enabling integrated incident and change management workflows. 
* **Incident Management Enhancements:** 

  * **Supported areas:** 

    * FinOps: Budget Alerts
    * CloudOps: Operational Alerts 
    * SecOps: Policy Violations and Security Alerts 
  * **Attribute Mapping:** Configure mappings between Test Customer 1 and Jira fields to ensure accurate data synchronization. 
  * **Customizable Incident Descriptions:** Tailor incident details by selecting relevant fields. 
* **Change Management Integration:** 

  * **Cost Recommendation Approvals:** Implement a structured approval process for cost optimization recommendations. 
  * **Attribute Mapping for Change Requests:** Define how Test Customer 1's cost recommendations translate into Jira change requests, facilitating automated execution upon approval. 

![Introduction](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2F7cM18zM2m3jGCWuDLLsUxP_doc.png?alt=media\&token=f602c55c-284d-452d-84a1-63c41184be89)

# Validating Account Details and Configuring Projects

Perform the following steps to configure and validate tool account details:

### 1\. Login to the Platform

You should see a landing page based on your preferences.

### 2\. Click a Jira Tool Account

To begin with, on the left navigation pane, click **Governance > Account Governance > Tools**. The **Integrated Tools** page appears and by default, the **Manage Tool Accounts** tab shows up.

To view **Jira Service Management** page, click **ITSM > JIRA Service Management**. Under the **Tool Account Name** column, click a tool account. The **Tool Account Summary** page appears.

![Click a Jira Tool Account](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2FbJEhLjDnm1PwrX9VMWAbSx_doc.png?alt=media\&token=f894dc3e-626c-4436-913b-0a1b36a9821e)

### 3\. Click "Incident Management"

Click the **Incident Management** tab to view details. This tab lists the projects as per its status, along with the mapped tenant or alert category.

![Click 'Incident Management'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2FgRJBsZcJkkkSk2HkToBvaT_doc.png?alt=media\&token=615b88bb-d332-46fb-8bc4-9f263e9e362a)

### 4\. Click "Change Management"

Click the **Change Management** tab to view details about projects and its status.

![Click 'Change Management'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2FjRE5v8G3EHtnWFvZDg5tWd_doc.png?alt=media\&token=53519c67-2c08-4071-9143-0f233c70d6c0)

### 5\. Return to the Previous Screen

Click the back arrow - pointing left to navigate to the configuration screen.

![Return to the Previous Screen](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2F3Hm7jLLgUpgv5Wztzi9UDy_doc.png?alt=media\&token=46eb1fb2-b8a5-4311-8567-b160341b37e5)

### 6\. Click "Add New" in the Incident Management Section

In the **Jira Service Management** page, under the **\#of Projects** column, click the number that appers corresponding to a tool account. You can now view the list of projects for a tool account.

To open the Incident Management section for a project, either click **Configure** or click **ellipses > Edit**.

Go to **Incident Management > FinOps - Budget Alert > Add New** to add new attributes.

![Click 'Add New' in the Incident Management Section](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2FmDnrsN9bdTsa8N9iZxenbq_doc.png?alt=media\&token=4f4109b0-c01f-4fab-ac81-a66b25d5069d)

### 7\. Click "Attribute Name" drop-down

In the **New Attribute** window, click the **Attribute Name** drop-down list and select an attribute name.

![Click 'Attribute Name' drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2Fahf9wsMyTNjMRhNJppnJM9_doc.png?alt=media\&token=45f9ff20-a55b-437d-969f-7970af26f9e5)

### 8\. Confirm Your Selection

Click **Ok** to confirm the attribute selection.

![Confirm Your Selection](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2FiSsE2VaQfp9xcYdKypkHWA_doc.png?alt=media\&token=967c6084-c666-45fa-b061-e5b39e41ac40)

### 9\. Select "Source"

In the **Source** field, select either **Direct** or **Request**.

* **Direct:** The value entered in this field will be mapped to the field selected in the attribute drop-down.
* **Request:** This is a drop-down that shows the field details from the tool. Users can select the required option from the drop-down to map to the **Attribute Name** field and then click **Ok**.

![Select 'Source'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2FkV1v92CTR7RN4guJkvH1ip_doc.png?alt=media\&token=8c54b5c9-061f-4a91-8365-f57a56f4009b)

### 10\. Add New Attribute

Click **Add** to add the new attribute.

![Add New Attribute](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2Fs8QDDMVzoimqusBGgSN94w_doc.png?alt=media\&token=efaa76ba-dfe0-44b5-a1b1-d32bdb7b4819)

### 11\. Select Options from "Descriptions" drop-down

In the **Descriptions** drop-down list, select all appropriate options for incident description.

![Select Options from 'Descriptions' drop-down](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2F6zCiJXGz1WQfuBJkG78fXu_doc.png?alt=media\&token=107ccdf5-8219-47b7-8107-7bfce01a22f8)

### 12\. Select Required Options

The selected values will be added to the incident description.

![Select Required Options](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2FtTWH8w6ajL4RpxpmBxcsop_doc.png?alt=media\&token=942e0c80-4d79-45a8-a475-b1806ce25396)

### 13\. Confirm Your Selection

Click **Ok** to confirm your selection.

![Confirm Your Selection](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2FbEQFJZ3tYcTXUyezARk5WB_doc.png?alt=media\&token=c6bfb1cd-71cb-4c3d-a210-a4c26c52a91f)

### 14\. Save & Apply

Click **Save & Apply**.

![Save & Apply](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2F5bF6eJdHgmMbjrJYm63yvn_doc.png?alt=media\&token=41535330-3379-4302-87bb-b54a9762feca)

### 15\. View Attribute Mapping for FinOps - Budget Alert

To view mapped attributes for configured projects, under the **Actions** column, click **ellipses > View**. The **Incident Management** tab opens by default. In the **FinOps - Budget Alert** section, view the mapped attributes.

![View Attribute Mapping for FinOps - Budget Alert](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2F7JD43sEgbLwroaSaxjbqYv_doc.png?alt=media\&token=b3f06aca-0e7c-46b9-a02e-ad0d8ce957c4)

### 16\. Navigate to CloudOps - Alert

Navigate to **CloudOps - Alert** section to view attribute mapping details.

![Navigate to CloudOps - Alert](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2F9dsbrs4xN3mXBXke7MDuyk_doc.png?alt=media\&token=a4ae3dd3-9963-4345-a6fd-1cf151b0486f)

### 17\. Navigate to SecOps - Policy Section

Navigate to **SecOps - Policy** section to view attribute mapping details.

![Navigate to SecOps - Policy Section](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2FbWm8TfVskZsEqMkfmCuPhk_doc.png?alt=media\&token=4338ace7-0821-4f32-9c55-c1910f351b8d)

### 18\. Navigate to SecOps - Security Alert Section

Navigate to **SecOps - Security Alert** section to view attribute mapping details.

![Navigate to SecOps - Security Alert Section](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2F7WVef2jHBa5cbT4FoKnE9i_doc.png?alt=media\&token=32cb59e4-0f00-4609-91ab-1b882ea71809)

### 19\. Click "Change Management"

Click the **Change Management** tab to view all the mapping details.

![Click 'Change Management'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2F9sNcsUz7dNX71exAtQgd1T_doc.png?alt=media\&token=b2ede2a5-2c53-4fa2-8847-36c97197d65b)

### 20\. View "FinOps - Cost Recommendation"

View attribute details in the **FinOps - Cost Recommendation** section.

![View 'FinOps - Cost Recommendation'](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2FsxvQZz6Mrvb1VMku9oADzR_doc.png?alt=media\&token=54a1188a-ef25-44f8-a03f-bc29cf378dc1)

### 21\. Return to Previous Page

Click the arrow pointing left to go to the previous screen.

![Return to Previous Page](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2F6vQCg2rCAvcXkPb9HSuVXc_doc.png?alt=media\&token=ea309c83-783d-49e7-b074-b7c986cea230)

### 22\. Click Ellipses

To manage the project, click the ellipses corresponding to a project.

![Click Ellipses](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2Ftw8Eea6osgFFncM8TvWKZS_doc.png?alt=media\&token=174bb575-8d8f-46f0-8619-f948a264a78e)

### 23\. Select an Action

Take any of the following actions:

* **View:** Select this option to view project details.
* **Configure:** Select this option to configure project details.
* **Edit:** Select this option to edit project details.
* **Disable:** Select this option to disable a project.

**Note:** The \[System\] Incident issue type must include the "Resolved" status to enable automatic resolution of system-generated incidents. If the "Resolved" status is not available, then incidents will not be auto-resolved and must be closed manually by the user.

**Note:** Before proceeding with the project configuration, ensure that your Jira project includes the issue types \[System\] Incident and \[System\] Change.

![Select an Action](https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F1Txkds9zsdL1YXHZLHEMrP%2Feqh9AZ8bKuhNd94z3rkjKs_doc.png?alt=media\&token=43de6891-d6fe-4942-a35b-2b6deafb803f)

This guide covered the process of navigating and configuring various settings for JIRA tool accounts, ensuring you can effectively validate details and set up projects as needed.

[Powered by **guidde**](https://www.guidde.com)
