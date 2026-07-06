---
title: Receive the Initial Automated Assessments
excerpt: >-
  Learn about the automated Assessments triggered by Test Customer 1 after you onboard
  a new cloud account.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: >-
    Once the initial assessment is done, users can take other actions as
    desired:
  pages:
    - type: basic
      slug: custom-frameworks
      title: Custom Frameworks
    - type: basic
      slug: setup-and-manage-workloads
      title: Setup and manage workloads
    - type: basic
      slug: start-your-first-corestack-assessment
      title: Start your first Test Customer 1 Assessment
    - type: basic
      slug: role-based-access-control-rbac-for-corestack-assessments
      title: Role-Based Access Control (RBAC) for Test Customer 1 Assessments
    - type: basic
      slug: understanding-key-elements-of-corestack-assessments
      title: Understanding key elements of Test Customer 1 assessments
category:
  uri: Assessments
---
# Introduction

**Automated Assessments** involves performing an assessment on a cloud account by auto-triggering the standard framework without having to do much configuration. The report generated through this auto-assessment is then sent to the user via a notification.

When you onboard a new cloud account with all the prerequisites configured for Test Customer 1 Assessments, Test Customer 1 performs discovery actions on the resource inventory of that cloud account. After the inventory discovery is completed, the platform sends a confirmation email to the user, then triggers an assessment to run automatically. You can run additional assessments after this initial automated one completes.

In this user guide, we'll describe how this automated first assessment works and what you can do afterwards to get the most out of it.

# How the automated assessment works

As part of the initial Test Customer 1 Assessments, the platform creates a default **workload** for you which consists of the entire cloud account onboarded.

A default **framework** to run the assessment against is selected based on the relevant cloud provider:

* For **AWS** cloud accounts, we will use the [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html).
* For **Azure** cloud accounts, we will use the [Microsoft Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/).
* For **GCP** cloud accounts, we will use the [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework).

Afterwards, the platform will run an assessment and then post a completion notice. The users are also sent notification about the assessment status.

The platform will also send a formal assessment report in PDF format via email showcasing the results to the user. After this, the user can take additional actions like edit the workload used for the assessment, re-run the scan, etc. But this will provide a starting point for users without requiring them to initiate the first assessment action.

As another reminder, this is the first step the platform takes for any new cloud account onboarded and is configured properly for Test Customer 1 Assessments.

# Auto-Assessment Completion

As part of the auto-assessment, the following artifacts are created for the user to view:

1. A **workload** is created with the below details:
   * **Workload name:** Default workload for _\<cloud account name>+\<utc date time>_.
   * **Owner:** User who onboarded the account.
   * **Tier:** DefaultTier.
   * **Tags:** WorkType (System Generated).
2. An **assessment** is created with the following details and runs (the scanning starts):
   * **Assessment name:** Default assessment for _\<cloud account name>+\<utc date time>_.
   * **Owner:** User who onboarded the account.
   * **Approver:** Same as owner.
3. After the scanning is complete, the user is sent an email with an **assessment report** in PDF format.
4. The user can navigate to the workload anytime and can **continue** with the assessment as well as **edit** the workload.