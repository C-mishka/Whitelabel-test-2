---
title: Start Your First Platform Assessment
excerpt: Learn how to run an assessment for a workload in Assessments.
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

Once you've [onboarded](doc:onboard-cloud-accounts-for-compass) a cloud account, you can either edit the initial assessment that runs automatically after onboarding, or create a new assessment (in this case, a *Workload Assessment*). The purpose of Assessments is to provide users with a way to clearly understand the state of their workloads for a particular cloud account and take steps to improve their performance and efficiency.

An **assessment** is a process where the platform analyzes all cloud resources in a workload as per the selected framework (e.g. AWS Well-Architected Framework). It then provides a set of questions and best practices for users to run through along with insights and remediation suggestions for any issues detected by the platform.

# Understanding the key elements of an Assessment

Assessments are comprised of different elements and actions that users will encounter as they progress through assessments, explained below:

* **Assessment definition:** The process of evaluating a workload against an established cloud framework.
* **Assessment run:** The tracking of the progress of a single assessment.
* **Pillars:** The top-level categories for a particular well-architected framework, under which assessment questions and any related best practices are sorted.
* **Questions:** Questions appear under the relevant pillars, and address key areas of a particular framework that your cloud workload should adhere to in order to meet the relevant standards. Questions can be answered either manually by users or automatically by executing policies. Each question contains a set of best practices.
* **Best practices:** Best practices are grouped under assessment questions, and can be marked to indicate whether or not a user's cloud account/workload meet their requirements, and/or to what extent. 

# Options for running an Assessment

Depending upon the scope of your workload, there are multiple assessment options you can choose to trigger:

* **AWS WAF:** This option will be available if your workload has AWS accounts set up under its tiers.
* **AZURE WAF:** This option will be available if your workload has Azure accounts set up under its tiers.
* **GCP WAF:** This option will be available if your workload has GCP accounts set up under its tiers.

For **AWS**, there are two options available while creating the assessment:

* **Start assessment without sync:** In this case, the assessment details will not sync with your AWS console.
* **Start assessment with sync:** In this case, the assessment details will be synced with your AWS console.

> 📘 Note:
>
> This AWS sync mentioned above will be a **ONE-WAY-SYNC** only. 
>
> Updates from the assessment will also be updated in your AWS console, but if any changes are made in the AWS console, those same changes won't be updated in your platform WAF assessment.

# Create a new Assessment

Follow the steps outlined below to create and run an assessment:

1. On the left-hand navigation bar, select **Assessments> Workload Assessments > Create Assessment**.

<Image align="center" className="border" border={true} src="https://files.readme.io/133cb34-corestack_assessments_workload-assessments-dashboard-create-highlight.png" />

* Alternatively, to create new assessment, on the left navigation pane, go to **Resource > Workloads >  Create** (corresponding to a workload).
* Alternatively, go to **Resource > Workloads  > Actions > Create Assessment**.

<Image align="center" className="border" border={true} src="https://files.readme.io/5449ce0-b6.png" />

2. On the **Create Assessment** form, fill the following fields:

   * In the **Assessment Name** box, type in a name for the assessment.

   * In the **Assessment Description** text box, type in a description for this assessment (for example, what it is for, which resources it is assessing, etc.).

   * In the **Assessment Owner** list, click to select a user you want to assign as the owner of this assessment (owners can update the assessment and submit for approval).

   * In the **Assessment Approver** list, click to select a user you want to assign as the approver for this assessment (approvers review the results and mark an assessment as formally approved).

   * In the **Workload Name** list, click to select a workload name for this assessment.

   * In the **Frameworks** list, click to select the framework on which the assessment will be run. A user can select multiple options in this field and then click **Ok**.

   * In the **Partner ID** box, type the partner ID. It is not mandatory to fill this field. If the partner ID is filled, then after the sync with AWS, this information can be viewed in the **Review Owner** field of AWS.

   * In the **Notification Configuration** field, click right to move the slider and enable notifications or click left to disable notifications. 

   * If the **Notification Configuration** field is enabled, then fill the following fields: 

     * In the **Email ID** box, type the email ID of the assessment owner to whom the notification about the assessment summary needs to be sent. You can enter up to 50 email IDs in this field. 
     * In the **Webhook** box, type the webhook links. You can enter up to 20 webhook links in this field. 
     * In the **Teams Webhook** box, type the Microsoft Teams webhook links. You can enter up to 20 webhook links in this field.

     <Image align="center" className="border" width="300px" border={true} src="https://files.readme.io/6c437df-a2.png" />

   <br />

<Image align="center" className="border" width="250px" border={true} src="https://files.readme.io/1d86737-corestack_assessments_create-workload-assessment-box.png" />

3. Click **Save** to save the assessment or click **Save & Run**. 
   * If an assessment listed on the **Assessment** screen has not yet started, then click **Begin Assessment** to start the assessment.

> 📘 Note:
>
> Users can use the **Add Filter** option to filter details as per the available filtering options. Alternately, users can also use the **Search** box to find the required information.

## Assessment Notification

After the scan is completed for an assessment, an email notification about the summary of assessment is sent to the assessment owner and any other configured users. The notification is only sent for assessments with a completed scan.  

The assessment notification provides information about the assessment that was triggered for a particular workload and also provides the execution details. It includes a pillar-wise count of issues – Verified, High Risk Issues (HRI), Medium Risk Issues (MRI), and Low Risk Issues (LRI). The notifications are sent every 24 hours after the data sync with the source is completed. 

Users receive the assessment notification only if notification configuration is enabled for a particular assessment. To enable notification configuration, refer to the steps in [Create a new assessment](https://docs.corestack.io/docs/start-your-first-corestack-assessment-copy#create-a-new-assessment). 

The assessment notification configuration can also be done from the **Assessment Information** screen. Perform the following steps to configure the assessment notification there: 

1. Navigate to **Assessments > Workload Assessments**. 
2. For a particular assessment, in the **Actions** column, click **Assessment Details**. On the **Assessment Details** screen, you can see the **Notification Configuration** section. 
3. In the **Notification Configuration** section, click **Configure**.\
   ![](https://files.readme.io/5ff3866-a3.png)
4. In the **Email ID** box, type the email ID of the assessment owner to whom notifications about the assessment summary need to be sent. You can enter up to 50 email IDs in this field. 
5. In the **Webhook** box, type the webhook links. You can enter up to 20 webhook links in this field.  
6. In the **Teams Webhook** box, type the Microsoft Teams webhook links. You can enter up to 20 webhook links in this field. 
7. Click **Save**.\
   ![](https://files.readme.io/8f7018d-a4.png)

> 📘 Note:
>
> If you want to disable the assessment notification at any time, then in the **Notification Configuration** section, move the slider to the left. The slider will be greyed out to show it is now disabled.

## Versioning for assessments

Assessments follow versioning rules. Those rules are as follows:

* Every edit made results in a new version.
* Any previous versions can be edited to create a new version. For example, *v1* is the version that was created with a new assessment. When you edit version v1 and make relevant changes, and then save it, the version saved version is *v2*.
* You can switch between versions of an assessment based on the need. 

<Image align="center" className="border" border={true} src="https://files.readme.io/2fb4c05-corestack_assessments_workload-assessment-details-versioning-highlight.png" />

* A single version will be marked as the *release* version. This version will be the one visible to other Assessments objects (i.e. workloads, frameworks).
* **Version History** tab shows the workload and framework details for an assessment. You can also view the current assessment version in the **Assessment In Progress** section.

<Image align="center" className="border" border={true} src="https://files.readme.io/3581fdd-corestack_assessments_workload-assessment-details-version-status-highlight.png" />

# Go through your Assessment

When you select an assessment to go through its details, or if you want to continue with an existing assessment, then you can go through the details of that assessment and each best practice.

For a particular assessment, you can view the *workload* it belongs to, the *framework* it belongs to, *assessment owner*, and *approver name* on the top of the screen. 

The overall *scan status* and *policy status* for an assessment is also displayed on the top of the screen. In addition to policy status, the *number of policies executed successfully, with issues,* and *with errors* for that assessment are also shown. 

The top-level categories are displayed in horizontal tabs, and you can click any tab (*System design, Operational excellence, Security, privacy, and compliance, Reliability, Cost optimization,* and *Performance optimization*) to view the best practices related to it.

For each *question* selected on the left pane, you can view the list of associated *best practices* on the right pane. Each question on the left panel shows the overall *risk* and *status*. For a particular question, the right panel also shows the *risk, assessment status for the selected question, scan status, policy status, owner name,* and *user* to whom the best practices are assigned.

For each best practice, you can view the *nature* of the best practice, *risk associated with it, scan status, policy status,* and the *status of the best practice*. Users can *comment* on a best practice, *add attachments*, and *view recommendations*.

Follow the steps outlined below to complete your assessment:

1. Go to **Assessments > Workload Assessments > Actions > Continue Assessment**.

<Image align="center" className="border" border={true} src="https://files.readme.io/1b520fe-corestack_assessments_workload-assessments-dashboard-continue-assessment-highlight.png" />

You can view lists of questions and best practices, along with a view along the top of the page showing the current assessment scan status, policy status, and the information you had entered while creating the assessment in the previous steps (for example, workload name, framework name, assessment owner, approver name, etc.).

The questions and best practices shown here align to the core pillars of the well-architected framework of whichever cloud platform you're using. The pillars for the selected framework in context are displayed in the platform UI as categories along the top banner (e.g. Cost Optimization, Operational Excellence, Performance Efficiency, Reliability, and Security). 

The **Policy Status** field (on the top of the screen) shows the overall status of executed policies related to an assessment. To know more about violations or successes, click **Successes** or **Issues** or **Errors**. You can see the details in a dialog box that pops-up.

The overall Risk, Status, Scan, and Policy Status for a particular question can be seen just above the list of best practices.

<Image align="center" className="border" border={true} src="https://files.readme.io/84a7806-corestack_assessments_workload-assessment-continue-assessment-highlight.png" />

The questions can be reviewed and addressed either by an individual architect or by a team of users (for example, Security Ops team), whichever suits your needs best.

> 📘 Note:
>
> * The **Applicable** field is enabled by default. This ensures that the selected question is included for the assessment.
> * To disable a question from assessment, move the slider to left and in the dialog box that opens, add comments in the **Reason** comment box, and click **Save**.
> * If a question is disabled, then it will not be used for that assessment, however, users can come back and enable it anytime.

2. To navigate between questions, select one question from the left-side menu shown as a numbered list.
   * Below each question are two status tags: the first indicating the risk associated **(Low/Medium/High)**, and the second indicating whether the status of workload **(Open/Verified/Not applicable/Verified With Exception)**.
3. After you have selected a question, you should see an expanded list of best practices arranged in rows at the right side of the screen.
4. Each question has an **Owner** and **Assign To** field shown alongside it. By default, the assessment owner is selected as the Owner and assignee for all best practices and questions.
   * Users assigned as the **Owner** are responsible for marking the question as resolved once it is completed.
   * Users assigned in the **Assign To** field are responsible for actually performing the actions needed to verify the best practice is being met.
   * Since some organizations might have separate teams or specialists who are best equipped to handle certain questions, this makes it easy to delegate questions to the relevant stakeholders inside your organization.

<Image align="center" className="border" border={true} src="https://files.readme.io/bc06b47-corestack_assessments_workload-assessments-dashboard-continue-assessment-question-highlight.png" />

5. To assign a specific question an owner, click the **Owner** list and select a user.

6. To assign a specific question to a team or individual, in the **Assign To** list, select one or multiple users and click **Ok**.

7. Update the **Status, Comments, Recommendation,** and **Attachments** fields for each best practice.\
   Each best practice has a short description about what it is about.
   * If the **Nature** of best practice is ***Automated***, that means the platform is able to validate it automatically. It will show "In progress" or highlight any issues once the scan is complete.
   * If the **Nature** of the best practice is ***Manual*** below a best practice item, that means a user needs to manually check and/or confirm that a particular best practice is being met (click the **Recommendation** field beside it for next step guidance).
   * The **Risk** level for a particular best practice can be **High/Medium/Low**. The risk associated with every best practice is shown below it.
   * To add a comment, click **Comments**, type in your comment in the text box, and then click **Post Comment** to submit it. Click the **X** icon on the top right corner of the dialog box to close it. When you click **Comments**, the comments posted earlier are shown below.
   * To add files, click **Attachments > Add Attachment > Select File >** select the attachment > **Upload**.  Once finished, click the **X** icon on the top right corner of the dialog box to close it. Attachments added by you are listed in the **Attachments** section.
   * To add custom recommendation for a best practice from this assessment, click **Recommendation > Edit >** type your recommendation > **Save**. Click the **X** icon on the top right corner of the dialog box to close it.

<Image align="center" className="border" border={true} src="https://files.readme.io/75a571b-corestack_assessments_workload-assessments-dashboard-continue-assessment-comment-attachments-recommendations-highlight.png" />

8. To address or review a best practice item, in the **Status** list, select **Open/Verified/Not Applicable**. You can even add comments, attachments, and recommendations as explained in above steps.
   * If there is a policy violation found for a particular automated best practice, then the user can click the red/yellow text that says **Issue/Error** and view the details about the policy that has been violated.
   * If the user wants to ignore the violation, then in the **Status** list, they can click **Verified with Exception**.

<Image align="center" className="border" border={true} src="https://files.readme.io/6120f02-corestack_assessments_workload-assessments-dashboard-continue-assessment-error-highlight.png" />

All best practices must be marked as "**resolved**" or "**not applicable**" before marking the question as resolved.

By following this process and completing questions in the assessment, you will get a comprehensive view of the current states of your workloads and can share the findings easily with other important members of your organization. And by organizing this information in one place, you can get the insights needed to start optimizing your cloud workloads according to best practices.

# Review your Assessment results

At any point, you can check the overall summary of your assessment, which provides an intuitive dashboard view of how many best practices you've completed, where any issues are detected, and how severe those issues are.

The **Assessment Summary** view shows a scorecard spectrum view at the bottom of the screen indicating how well your workload is meeting best practices based on the questions that have been addressed. It also shows smaller, individual scorecards below indicating scores across each of the core pillars of the well-architected framework.

* A **lower score** (red color) means it is critical that you take the actions necessary to resolve any issues to meet best practices.
* A **higher score** (green color) means you are meeting most if not all best practices, and have a well-postured workload.

> 📘 Assessment score calculation
>
> Here are more details about how the platform calculates its assessment scores:
>
> ### Risk
>
> The **risk** for each question is determined based on their underlying best practices' risk and their open status. Only best practices with the **open** status are considered when calculating a question's risk.
>
> If a question has all its best practices resolved, then the risk for that question will be **'None'**. However if a question contains at least one best practice with a **High, Medium,** or **Low** severity/risk in an **Open** state, then the question's risk will also be set to *High, Medium,* or *Low*, respectively, based on that.
>
> ### Score Calculation for Assessments
>
> **Score:**\
> Count of resolved best practices / Count of applicable best practices
>
> **Progress Status:**\
> (Count of resolved best practices + Count of best practices that are not applicable) / Total best practices
>
> The same scoring is used for calculating the **pillar score** and/or **assessment score**. In both cases, all the questions within the pillar or the assessment will be considered.

Follow the steps outlined below to review your assessment outcomes:

1. In the platform, click **Assessments > Workload Assessments > View** (under **Active Assessment** column) corresponding to an assessment you would like to review.

<Image align="center" className="border" border={true} src="https://files.readme.io/21ac3fe-corestack_assessments_workload-assessments-dashboard-view-highlight.png" />

On the *Assessment Summary* screen, you can see doughnut charts and at the bottom of the screen, you can see the framework score along with category-wise scores of best practices. You can see the number of issues and improvement recommendations as well.

2. Hover the mouse pointer anywhere on the doughnut graphs to view the count of best practices as per risk or status. Risk can be **Low/High/Medium** and status can be **Not Applicable/Open/Verified**.

<Image align="center" className="border" border={true} src="https://files.readme.io/10eda00-corestack_assessments_workload-assessment-summary-viewby-highlight-1.png" />

3. To view the best practices as per the questions, in the **View By** list, select **Questions**.
   * The **Best Practice** option is selected by default.
   * Scroll to the bottom of the screen to view the count of best practices.

<Image align="center" className="border" border={true} src="https://files.readme.io/2340384-corestack_assessments_workload-assessment-summary-viewby-highlight-2.png" />

4. To continue with your assessment on the assessment page, click **Continue Assessment**.
5. To export assessment results, select **Export** in the top-right corner of the dashboard view, then select **PDF** or **JPEG** to download the information in either file format.

   The PDF export generates the assessment report in PDF format and the JPEG export generates an assessment summary image. This allows you to share information like overall status, policy alignment, issue resolution suggestions, and more with other stakeholders.

> 📘 Other actions on the results page:
>
> * Click **Create Milestone** to create a new milestone. The steps to create a milestone are explained more in the next section below.
> * Click either **Abandon** to discard the selected assessment, or click **Approve** to approve the selected assessment.
> * Click **Continue Filtered Assessment** to get a filtered view of graphs.

# Create a milestone

A **milestone** is a snapshot of workload assessment in the state it's in at that particular point in time. 

Milestones can be created anytime after an assessment has started, and milestones will also be automatically created at the time of an assessment's approval.

Follow the steps outlined below to create a milestone for an assessment:

1. To create a milestone for a particular assessment, click **Assessments > Workload Assessments > Actions > Assessment Details**. All the assessment details are displayed.

<Image align="center" className="border" border={true} src="https://files.readme.io/aedeae1-corestack_assessments_workload-assessments-dashboard-actions-assessment-details-highlight.png" />

* Alternatively, to create a milestone, click **Assessments > Workload Assessments > View** (under **Active Assessment** column) corresponding to an assessment. The **Assessment Summary** screen appears.

2. Click **Create Milestone**.
3. In the **Milestone Name** box, type the name of the milestone and then click **Save**.

<Image align="center" className="border" border={true} src="https://files.readme.io/5589919-corestack_assessments_workload-assessment-create-milestone-highlight.png" />

The **Milestone Summary** section at the bottom of the screen shows the milestone details.

<Image align="center" className="border" border={true} src="https://files.readme.io/afc784e-corestack_assessments_workload-assessment-milestone-results-highlight.png" />

After the milestones are run completely, the scores shows up. The scores depends on the best practices that are followed. Each pillar has scores which are aggregated to arrive at the overall score.

* **Automatic Best Practices:** These best practices have platform policies associated with them. Some of the issues that are brought up after the milestones are run can be set to be remediated automatically and some can be remediated manually.
* **Manual Best Practices:** These best practices don’t have policies associated with them.

> 📘 Other actions available on the "Assessment Details" screen:
>
> * Click **Continue Assessment** to go to the assessment screen (with the list of questions and best practices) of the selected assessment and continue the assessment process.
> * Click **Abandon** to stop running the assessment.
> * To make changes in the assessment's basic information, click **Edit** in the **Basic Information** section, make any changes, then click **Save**.
> * To modify the workload or frameworks details, click **Edit** in the **Assessment Information** section, select the relevant options in the dialog box, then click **Save**. Every time you update the assessment information, a new version of the assessment will be created.
> * In the **Assessment Information** section, click **Version History** to view the version details.
> * The **Assessment In Progress** section shows the selected version of assessment, workload name and version, framework name, and a progress bar with assessment completion percentage.
> * In the **Assessment Progress** field, click **View** to view the Assessment Summary.
> * **Assessment Score Timeline:** This graph shows assessment score for a particular date.

As mentioned previously, assessments aren't one-time processes. They can be run continuously at different periods, which is why saving milestones is useful. It gives you a historical understanding of the state of your workloads over time.

# Submit and approve an Assessment

Once any items are completed, the user(s) assigned the "**Assessment Owner**" role can submit them for approval. The user assigned the "**Approver**" role can then review the assessment and mark things as approved.

Follow the steps explained below to approve an assessment:

1. When the user with Approver role logs in to the platform to review a particular assessment, under the **Active Assessment** column, they must click **view**.
2. Click **Approve** or **Abandon** to approve or reject an assessment.
   * If **rejected**, then the assessment Owner is notified by email to edit the assessment and re-submit for approval.
   * If **approved**, then the assessment Owner should see a new **Create Milestone** button on the assessment summary page. Click this to create a milestone (explained above).

# Workload Assessment Summary Report

The **Workload Assessment Summary Report** provides a high-level overview and perspective based on the latest scan of a workload assessment. 

The assessment summary report shows the assessment name, description, framework name, workload date, and report date on the first page.  

The various sections within a Workload Assessment Summary Report are explained in the sections below. 

## Generating the Workload Assessment Summary Report

Perform the following steps to generate the Workload Assessment Summary Report: 

1. In the platform, go to **Assessments > Workload Assessments.** 
2. Browse to a particular assessment, then in the **Active Assessment** column click **view**. 
3. Click **Export > Workload Assessment Summary Report.**\
   ![](https://files.readme.io/44ac341-Picture2.png)

The Workload Assessment Summary Report can now be downloaded and viewed. 

## Key Report Sections

### Question Status by Pillar

This section shows the count of questions in various status as per pillars. You can also see the total question count and total count as per different statuses. 

<Image align="center" className="border" border={true} src="https://files.readme.io/209f4e9-a1.png" />

### Best Practice Status by Pillar

This section shows the count of best practices in various states as per different pillars. You can also see the total best practice count and count as per different statuses. 

<Image align="center" className="border" border={true} src="https://files.readme.io/bc5f2fa-a2.png" />

### Number of Questions that must be addressed to reach 45%, 75%, and 100% coverage across severities

This section shows the count of questions that must be addressed to reach 45%, 75%, and 100% coverage, \* respectively.  

\**Coverage* can be used interchangeably with the term *verified*. They mean the same. 

<Image align="center" className="border" border={true} src="https://files.readme.io/e0b223d-a3.png" />

You can better understand this table with the help of an example. There are four tiles we can see on the top of the table: **Open Questions, HRI Questions, MRI Questions,** and **LRI Questions.**

* To meet the question coverage of **45%**, the user must address overall **26 questions** (26 HRIs + 0 MRIs + 0 LRIs). 
* To meet the coverage of **75%**, the user must address overall **44 questions** (44 HRIs + 0 MRIs + 0 LRIs). 
* And to meet the coverage of **100%**, the user must address overall **59 questions** (46 HRIs + 11 MRIs + 2 LRIs). 

The order in which questions need to be addressed are **HRIs > MRIs > LRIs**. This implies that HRIs have the highest priority, followed by MRIs and then LRIs. 

For 75% coverage, refer to the calculation shown below. 

**Total count of questions: 60** (you can refer to this in the **Question Status by Pillar** section of the report) 

**Open questions: 59**

Step 1 – Total number of questions to be addressed for 75% coverage is ***total count of questions\*75%*** -- 60\*(75/100) = 45 

Step2 – Count of questions already covered is the ***difference of total count of questions and open questions*** -- 60 - 59 = 1 

Step 3 – Number of questions yet to be addressed for 75% coverage is ***difference of values from step 1 and step 2*** -- 45 - 1 = 44 

The number of questions yet to be addressed for a particular coverage is the sum of HRI, MRI, and LRI. In the above example, the total questions to be addressed are **44 HRIs + 0 MRIs + 0 LRIs = 44.** 

The calculation for 45% and 100% is similar to the 75% calculation explained above. 

### Number of Best Practices that must be addressed to reach 45%, 75%, and 100% coverage across severities

This section shows the count of best practices across HRI, MRI, and LRI that must be addressed to reach 45%, 75%, and 100% coverage\*. 

\**Coverage* can be used interchangeably with the term *verified*. They mean the same. 

<Image align="center" className="border" border={true} src="https://files.readme.io/ddfd38a-a4.png" />

Let us understand this table with the help of an example. There are four tiles we can see on the top of the table: **Open Best Practices, HRI Best Practices, MRI Best Practices,** and **LRI Best Practices.**

* To meet the best practice coverage of **45%**, the user must address **overall 75 best practices** (75 HRIs + 0 MRIs + 0 LRIs). 
* To meet the coverage of **75%**, the user must address **overall 175 best practices** (99 HRIs + 76 MRIs + 0 LRIs). 
* And to meet the coverage of **100%**, the user must address overall **258 best practices** (99 HRIs + 110 MRIs + 49 LRIs). 

The order in which best practices need to be addressed are **HRIs > MRIs > LRIs.** This implies that HRIs have the highest priority, followed by MRIs and then LRIs. 

For 75% coverage, refer to the calculation shown below. 

**Total count of best practices: 334** (refer to the **Best Practice Status by Pillar** section of the report to know this number) 

**Open best practices: 258**

Step 1 – Total number of best practices to be addressed for 75% coverage is ***total count of best practices\*75%*** -- 334\*(75/100) = 251 

Step 2 – Count of best practices already covered is the ***difference of total count of best practices and open best practices*** -- 334-258 = 76 

Step 3 – Number of best practices yet to be addressed for 75% coverage is ***difference of values from step 1 and step 2*** -- 251-76 = 175 

Number of best practices yet to be addressed for a particular coverage is sum of HRI, MRI, and LRI. In above example, total best practices to be addressed are **99 HRIs + 76 MRIs + 0 LRIs = 175.**

The calculation for 45% and 100% is similar to the 75% calculation explained above. 

### Summary of Resource Violations

This section shows the total count of resource violations. 

<Image align="center" className="border" width="400px" border={true} src="https://files.readme.io/0728c00-a5.png" />

### Top Region by Resource Violation Count

This section shows the datacenter region (and associated cloud provider) with the highest number of resource violations.

<Image align="center" src="https://files.readme.io/b5c893c-a6.png" />

### Top Cloud Account by Resource Violation Count

This section shows the cloud account (and associated cloud provider) with the highest number of resource violations. 

<Image align="center" src="https://files.readme.io/01eb599-a7.png" />

### Top 5 Resource Categories by Resource Violation Count

This section shows the top five cloud resource categories (and associated cloud providers) by their respective resource violation counts. 

<Image align="center" className="border" border={true} src="https://files.readme.io/7ca34ec-a8.png" />

### Top 5 Resources that are violating across the most Best Practices

This section shows the top five  cloud resources with violations across all the available policies. Counts of the associated questions and best practices are also shown. 

<Image align="center" className="border" border={true} src="https://files.readme.io/284987e-a11.png" />

### Top 5 Policies that are violating across the most Best Practices

This section shows the top five policies that have the most violations across all the available best practices. Counts of the associated questions and best practices are also shown. 

<Image align="center" className="border" border={true} src="https://files.readme.io/60f1ad3-a10.png" />

### Top 5 Policies that are violating across the most Resources

This section shows the top five policies that have the most violating resources. Counts of the associated questions and best practices are also shown.

<Image align="center" className="border" border={true} src="https://files.readme.io/4fb6948-a9.png" />

# Workload Assessment Detailed Report

The **Workload Assessment Detailed Report** is a detailed report that provides detailed information about a particular workload assessment. This is a huge and detailed report. You can view this report in PDF format. 

This first page of the report conveys the assessment name, assessment framework, workload name, and report date. A ***Table of Content*** has been added for easy navigation to the required section in the report. The detailed report includes the following information:

* **Assessment Summary:** This section provides the count of questions and best practices in various status for the available pillars.
* **Workload Assessment Summary by Best Practices:** This section provides detailed information about the best practices and its status in various pillars (the pillars vary for a report based on the selected framework). Through this section, you will know about the nature, severity, status, and violated resources related to best practices.
* **Workload Assessment Details with Resources:** This section provides detailed information about various resources for the available pillars (the pillars vary for a report based on the selected framework). Through this section, you can know about the resource violations.

## Generating the Workload Assessment Detailed Report

Perform the following steps to generate the Workload Assessment Detailed Report: 

1. In the Test Customer 1 application, go to **Assessments > Workload Assessments.** 

2. Browse to a particular assessment, then in the **Active Assessment** column click **view**. 

3. Click **Export > Workload Assessment Detailed Report.**\
   ![](https://files.readme.io/71465e7-b2.png)

4. Click **Download** to view the report in PDF format.

<Image align="center" className="border" border={true} src="https://files.readme.io/250f29d-b1.png" />

The Workload Assessment Detailed Report can now be downloaded and viewed.

# Page View

Users can apply assessment filters and save that view as a ***page view*** for **Workload Assessments** and **Workloads** pages. After you have saved a page view, you can access that page view anytime and there will be no need to apply filters again.  

The filters you applied earlier on the **Workload Assessments/Workloads** page while saving that view will appear by default. Every user can save their own view so that they can access it anytime.  

## Save a New Page View

Perform the following steps to save a new page view: 

1. Go to the **Workload Assessments/Workloads** page and apply the relevant filters. 
2. Click the three vertical dots > **Create New View**. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/e635c4a-b1.png" />
3. In the **Create New View** dialog box, in the **Name** box, type the name of the new view that you would like to save, and then click **Save**. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/1d81d99-b2.png" />

A new page view is saved now. 

## Update Page View

Perform the following steps to update an existing view: 

1. To update an existing view, apply the required filters. 
2. Click the three vertical dots > **Update View**. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/a58c768-b3.png" />

A confirmation message is displayed, and the updated view is saved as per the filters applied by you. 

> 📘 Note:
>
> * If you have multiple views saved and would like to switch to another view, then on the top of the page, click the **View** list, and then choose the view name that you would like to see.  
> * You can click the **three vertical dots > Reset to View** to reset the existing view. 
> * To delete a view, in the **View** list, click the **delete** icon next to the view name that needs to be deleted. 
> * Ensure that the view name is unique.

# Remediation Support

On the **Assessments** page, users can now initiate remediation for policy violations for the policies executed as part of Assessments. 

Perform the following steps to remediate a policy violation: 

1. Navigate to **Assessments > Workload Assessments** > select the **three vertical dots** in the **Actions** column for an assessment > **Continue Assessment**. 
2. On a particular assessment page, click **Issue**. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/48df252-b3.png" />

The ***Issues*** dialog box opens. 

3. Click a policy issue to expand it. A list of policies will be displayed. 
4. Click a policy and click the checkbox(es) to select the required resources. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/c7b0e2d-b4.png" />
5. Click **Action > Enable Bucket Logging**.  

   <Image align="center" className="border" border={true} src="https://files.readme.io/3651e3e-b1.png" />

The ***Remediation Input Parameters*** dialog box opens. 

> 📘 Note:
>
> The remediation checkboxes are only enabled for the Open and Failed job statuses.

6. In the **Target Bucket Name** box, type the target bucket name. 
7. In the **Target Prefix** box, type the target prefix. 
8. Click **Remediate**.  

   <Image align="center" className="border" border={true} src="https://files.readme.io/eb752e0-b2.png" />

A message displays confirming that the remediation is complete. You should now be able to see **Job Name** added in the policy table. 

9. In the **Job Name** column, click a job name. This takes you to the **Job History** page where you can view additional job details. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/7490d82-b5.png" />

The different **Remediation Statuses** that a user can view are: 

* Open
* In-progress 
* Failed 
* Success
