---
title: Templates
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
  uri: CloudOps
---
## Introduction

Orchestration Templates are essentially infrastructure automation instructions written in "YAML" or "JSON" format. Templates can have multiple tasks within them, each of them performing a specific action in a target cloud or a tool. You may also have a single template to orchestrate across multiple cloud(s) and/or tool(s).

Test Customer 1 supports Templates of the formats: AWS CFN, Azure ARM, OpenStack HEAT, OpenStack MISTRAL, Terraform, Oracle, DM.

One of the key differentiators of Test Customer 1 is its support for cloud-native DSL (Domain Specific Language) which ensures that there is no limitation in terms of the supported services within that platform.

For example, you can execute:

* CFN Templates against AWS
* ARM Templates against Azure
* HEAT, MISTRAL, and Terraform Templates against OpenStack Public/Private Cloud Accounts

You can bring into Test Customer 1 any of these templates with ease and re-use them outside of Test Customer 1 if required.

## Navigation

Navigate to Automation submenu under Operations in the Left navigation menu and select Templates option to land in Templates (Marketplace).

The tabs at the top represent the scope of the templates. You can see 2 tabs: *Marketplace* and *My Templates*.

### Marketplace

Test Customer 1 provides a wide range of pre-defined templates which can help in realizing multiple use cases. The marketplace lists the templates available across multiple clouds and tools. These are pre-loaded for all subscriptions and are FREE to be executed on-demand or scheduled.

These templates are available across all tenants and are usually created by the Product Administrator.

> 📘 Tip:
>
> These templates have the scope value set to Global.

> 🚧 Note:
>
> * After the default template is added in Test Customer 1, there would be an approximate sync time required (which might be for of 30 minutes or more) to view the template added by you. Till then, you will see a message "*Template Synchronization is in progress. Please check back after some time.*"
> * In case of any discrepancies, we advise you to contact **[support@corestack.io](mailto:support@corestack.io)**.

### My Templates

These templates have been created by users within the tenant. These are available only for users within the tenant. You can add more templates or edit/delete existing templates in this tab based on your role and access policies.

> 📘 Tip:
>
> These templates have the scope value set to Tenants.

> 🚧 Note:
>
> * After the default template is added in Test Customer 1, there would be an approximate sync time required (which might be for of 30 minutes or more) to view the template added by you. Till then, you will see a message "*Template Synchronization is in progress. Please check back after some time.*"
> * In case of any discrepancies, we advise you to contact **[support@corestack.io](mailto:support@corestack.io)**.

## Search and Filter Templates

Test Customer 1 offers search and filter functions to help quickly look for the templates you need to execute. The Search bar is available just above the templates list. To Filter Templates, you can click on the "Filter" icon placed to the right end above the templates list.

![](https://files.readme.io/26d1239-01-Operations-Templates-Search-and-Filter-Templates-01.png "01-Operations-Templates-Search-and-Filter-Templates-01.png")

The Text Search helps you search using any string available in the following fields:

* Name of the Template
* Description of the Template
* Type
* DSL
* Classification
* Service

The text search is thus quite useful in refining your search results based on any little information you have on the preferred result set.

Test Customer 1 also offers Filters to help you narrow down the list of templates by using one or a combination of filters. On clicking the Filter icon, you will see the list of Filter options available as shown below. Select the preferred options and click on "Apply Filter" button at the bottom of this box.

![](https://files.readme.io/a3722b4-02-Operations-Templates-Search-and-Filter-Templates-02.png "02-Operations-Templates-Search-and-Filter-Templates-02.png")

![](https://files.readme.io/bdebfb0-03-Operations-Templates-Search-and-Filter-Templates-03.png "03-Operations-Templates-Search-and-Filter-Templates-03.png")

> 📘 Tip:
>
> Use the *Reset* button to quickly remove all selected filters and view all results.

Once you decide on a template that you would like to try out, you can execute it on-demand or schedule it for a one-time or recurring execution(s) in future.

## View Template Details

To get more information about a specific template, click on the template to open the 'Template Detail' page. You can view the attributes related to the template and update the values if required by clicking on Update.

![](https://files.readme.io/cfaf75a-04-Operations-Templates-View-Template-Details-01.png "04-Operations-Templates-View-Template-Details-01.png")

The actual content of the template, which is in 'YAML' or 'JSON' format is also displayed. Click 'Edit' button and make changes to the content if required.

![](https://files.readme.io/4aa36c5-05-Operations-Templates-View-Template-Details-02.png "05-Operations-Templates-View-Template-Details-02.png")

## Template Actions

Template actions will be shown to every template listed when you are hovering mouse on a template. The list of actions depends on the scope of the template (Marketplace, My Templates) and the RBAC access for templates that user has.

![](https://files.readme.io/b64a6e7-06-Operations-Templates-Template-Actions-01.png "06-Operations-Templates-Template-Actions-01.png")

1. **Execute** – Executes the template immediately and redirects to "Job history" where you can see the status and output of the execution.
2. **Edit**– Modifies the properties, content, metadata of the Template. It's like Template Create workflow.
3. **Schedules** – Similar to Execute, but schedules it to be run later once/multiple times.
4. **Delete** – Deletes the template

## Execute Template

Executes the template against *Cloud Accounts* and performs the tasks specified in the template. In 'Job History' you can find the status and outputs for this execution. Execute requires following inputs:

1. **Job Name** – Optional. If not given system will generates this.
2. **Cloud Account** – Cloud Account need to be used for execution.
3. **Cloud Account Additional Info** – Additional Info of Cloud Account (E.g., Resource Group, Location, Region).
4. **Execution Parameters** – Additional parameters from the Template.

A sample Template execute window, for a simple example of taking an **"AWS\_EC2\_Instance\_With\_SecurityGroup"** is shown below:

* The *Cloud Accounts* lists the available list of AWS cloud accounts in this Tenant.

![](https://files.readme.io/3dd6ad3-07-Operations-Templates-Execute-Template-01.png "07-Operations-Templates-Execute-Template-01.png")

* Once the Cloud Account details are selected, click on "Load Execute parameters" to get the input parameters of the template.

![](https://files.readme.io/1fabefd-08-Operations-Templates-Execute-Template-02.png "08-Operations-Templates-Execute-Template-02.png")

* You can enter/select values from dropdown for input params based on need and hit "Run" to execute the template.
* Once a template is executed, it is run as a "Job" within Test Customer 1. You can check the execution logs and job status from the "Job History" tab.

> 📘 Tips:
>
> * Most of the input parameter values are fetched automatically from the respective cloud account. This is very useful in choosing real-time values from the cloud. There is no need to login to the AWS Console to refer these details.
> * You can use the "?" on the right side of each input parameter to understand more about the parameter.

## Terraform Templates

In addition to being able to execute and manage orchestration templates from a base of pre-existing templates, users can also execute Terraform templates in the platform from a GitHub Enterprise code repository via an integration.

With this feature, users can store their Terraform code in a GitHub Enterprise repository and then configure a pipeline that automatically pulls the code and executes it. This enables teams to collaborate on infrastructure configuration and allows for easy version control and auditing of changes.

> 📘 CI/CD Config File Management
>
> * Automation available through the platform now provides the opportunity to edit/manage the saved CI/CD config files on the GitHub deployment repo for provisioned resources. Users will be able to perform an edit and save the changes in the config management of provisioned resources.
> * After a user edits and saves these pre-existing CI/CD configuration files on the deployment repo for the provisioned resources through the platform, the existing Azure DevOps/ADO pipeline will detect the changes to these CI/CD config files and trigger the pipeline execution. This in turn will update the configuration setting of the resource on the target account.

### Enable Access to your GitHub Repository

Users can authorize GitHub repository access with a personal access token, which will enable them to clone and run Terraform templates stored in GitHub through the platform.

To do this, start by clicking the plus icon (+) on the **Automation > Templates > My templates** page to open the **Create Template** menu.

![](https://files.readme.io/1741fb0-small-Templates___Test Customer 1__Mozilla_Firefox_4_27_2023_3_26_00_PM.png)

After users provide all the necessary details in the **Template Property** section, they can select the **Git** option under the **Template Content** section.  

<Image align="center" className="border" border={true} src="https://files.readme.io/fe8ef6d-small-Templates___Test Customer 1__Mozilla_Firefox_4_27_2023_3_28_59_PM.png" />

<Image align="center" className="border" border={true} src="https://files.readme.io/ebd2247-small-Templates___Test Customer 1__Mozilla_Firefox_4_27_2023_3_29_07_PM.png" />

At this point, users can upload individual or multiple Terraform folders through a .zip file through the import feature.

Users can choose the optional values from Terraform and leave them as optional in the platform during template execution without them being mandated.

### Viewing Terraform Template Content

After a template is imported or created under the Terraform category, users can view it by selecting it from the available templates, then selecting the content tab. This will show the Terraform template content with proper coding alignment in order to help interpret the code.

<Image align="center" src="https://files.readme.io/b6b2feb-image.png" />

### View and Download .tfstate file for Executed Terraform Templates

During the execution of a Terraform template, users will be able to view the .tfstate file created as part of the execution.

This is shown as a card under the *Job History* tab. Select that tab and then select the *Terraform State* tab for any executed Terraform templates along the right side to view the code contents of the file. This file can also be downloadable for reference by clicking the *download* icon.

![](https://files.readme.io/f0e2c23-image.png)

> 📘 Note:
>
> * **Upload JSON Support:** The platform now provides the ability to upload Terraform templates through JSON.
> * Users can choose either **.json** or **.tf** format to save and commit their Terraform template parameters.
> * **Download Job Result:** The platform now supports the download of executed Terraform job logs.

### Deleting and Rolling Back Templates that Failed to Execute

Users can use the ‘delete’ option when a particular template fails to execute, which will act as a rollback to remove all the changes made and bring it back to its original state, so that it can be re-run later.

Users can access this option under the *Job History* tab by selecting the delete icon from the available action buttons along the top of the page.

<Image align="center" className="border" border={true} src="https://files.readme.io/ae252ee-image.png" />

## Schedule Template

This schedules the template execution to be run later once or multiple times. For example, you can schedule backup for an Instance daily. The schedule requires the following details:

1. **Name** – Name of the schedule.
2. **Description** – Detailed description about the schedule.
3. **Schedule Settings** – Execution options. Template can be scheduled to execute Once or to repeat after specified Minutes, Hours, Daily, Weekly, Monthly, and Yearly.
4. **Cloud Account** – Cloud Account need to be used for execution.
5. **Cloud Account Additional Info** – Additional Info of Cloud Account (e.g. Resource Group, Location, Region).
6. **Execution Parameters** – Additional parameters from the Template.

An example screenshot of scheduling a template is shown below:

![](https://files.readme.io/e88bf92-09-Operations-Templates-Schedule-Template-01.png "09-Operations-Templates-Schedule-Template-01.png")

The list of schedules created for that specific tenant can be viewed from the *Schedules* tab.

## Create (Upload) Custom Templates

Test Customer 1 also provides the option for users to upload their own templates and use them to execute against their service accounts. Follow the steps given below: Use the '+' button next to the 'Search' bar at top right.\
Template create window will have 3 sections as follows: *Properties*, *Content*, and *Metadata*.

| **Group**  | **Field**       | **Description**                                                                                                                                          |
| ---------- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Properties | Name            | Name of the template.                                                                                                                                    |
| Properties | Engine Type     | Engine of the template. E.g., CFN, ARM, Mistral Heat.                                                                                                    |
| Properties | Type            | Cloud or Integrated Tool                                                                                                                                 |
| Properties | Services        | Services based on Type. E.g., If type is Cloud Account service or Tool Account service                                                                   |
| Properties | Classifications | Classification of the template like Provisioning, Configure, Backup etc.                                                                                 |
| Properties | Scope           | Scope of the template.                                                                                                                                   |
| Properties | Input Source    | Defaults to Templates                                                                                                                                    |
| Content    | Content Type    | File or URL. File option used to upload the template content as file where URL option is used download from that URL. This URL may any downloadable URL. |
| Content    | Browse          | File Upload                                                                                                                                              |
| Content    | URL             | URL to download the content file.                                                                                                                        |
| Metadata   | Description     | Detailed description of the template with purpose and use cases.                                                                                         |
| Metadata   | Operation Level | Support level of IT Operation Management required to handle this operation in Cloud manually.                                                            |
| Metadata   | Operation Time  | Approximate time will be spent by Operation level person to do this operation manually.                                                                  |
| Metadata   | Tags            | Custom key – value tags that can help in grouping and searching templates.                                                                               |

![](https://files.readme.io/9509bf4-10-Operations-Templates-Create-Upload-Custom-Template-01.png "10-Operations-Templates-Create-Upload-Custom-Template-01.png")

![](https://files.readme.io/12f30d9-11-Operations-Templates-Create-Upload-Custom-Template-02.png "11-Operations-Templates-Create-Upload-Custom-Template-02.png")

![](https://files.readme.io/7cb8a84-12-Operations-Templates-Create-Upload-Custom-Template-03.png "12-Operations-Templates-Create-Upload-Custom-Template-03.png")

## Job History

Lists all template executions of the current tenant. A sample screenshot is shown below. The tabs at the top right represents the archive status of jobs. You can see 2 tabs: **Active Jobs** and **Archived Jobs**.

![](https://files.readme.io/885d161-13-Operations-Templates-Job-History-01.png "13-Operations-Templates-Job-History-01.png")

The **Template Job History** page offers search and filter functions to help quickly look for the executions. The Search bar is available just above the jobs list. To Filter Jobs, you can click on the "Filter" icon placed to the right end above the Job detail tab.

Template Job History page also has Archive, Un-Archive and Delete Actions. These actions can be used to have limited number of executions in Job history page.

Job history page has option to refresh the Jobs list. This will help when you are landing here from template execute page. By the time you are landing the Job might be IN\_PROGRESS state. This will help to refresh the status.

Template Jobs list show the following columns in the list.

1. **Template Name** – Name of the Template executed.
2. **Job Name** – Name of the Job which is generated by the Test Customer 1 with Template name and some random characters.
3. **Cloud Accounts** – Name of the Cloud Account selected when executing.
4. **Run Date** – Date & Time of the Job execution.
5. **Type** – Execution Type (On-Demand, Scheduled, or System).
6. **Status** – Status of the Job execution.
7. **Actions** – Actions will be available for CloudFormation and HEAT templates. In CloudFormation and HEAT each template execution considered as stack, which supports the update and delete actions. Update action used to update the attributes of the resources where Delete action removed all the resources created by that execution.

Template Job Detail will be shown on clicking Job from the list. This will show three tabs. Inputs, Output, and Task.

1. **Inputs** – Cloud Account details and input parameters passed for the execution.
2. **Output** – Outputs from the template execution.
3. **Task** – List of tasks or resources executed in this template.

## Schedules

Lists all template execution schedules of the current tenant. The tabs at the top right represents the schedule status. You can see 2 tabs: **Upcoming** and **Past**. Upcoming will list the schedules which are active, to be execute on future based on its scheduled time. *Past* will list the schedules which are no longer going to be executed. For example, *Scheduled Once* will be moved to the **Past** tab after its execution.

A sample screenshot is shown below:

![](https://files.readme.io/b0a8255-14-Operations-Templates-Schedules-01.png "14-Operations-Templates-Schedules-01.png")

The **Template Schedules** page offers search and filter functions to help quickly look for the schedules. The Search bar is available just above the schedules list. To Filter Jobs, you can click on the "Filter" icon placed to the right end above the Schedule detail tab.

Template Schedules list show the following columns in the list:

1. **Schedule Name** – Name of the schedule.
2. **Template** – Name of the Template Scheduled.
3. **Recurrence** – Recurrence of the Schedule (Once/ Daily / Weekly / Monthly / Yearly).
4. **Next Run Time** – Date and Time of the Next execution.
5. **Requested By** – Test Customer 1 username who created the schedule.

Template Schedule Detail will be shown on clicking Schedule from the list. This will show the execution history the schedule which will redirect to Job history page and filter by this schedule. It's also supports the following actions on schedule.

1. **Edit (All Occurrences)** – Modifies the Schedule like Schedule Create.
2. **Delete (All Occurrences)** – Deletes the Schedules.

Test Customer 1 also provides control over the next execution of the schedule. You can remove the next execution or can edit the next execution time alone without modifying the schedule. 

For example, in a daily 12pm schedule, you can change the time of the next execution.
