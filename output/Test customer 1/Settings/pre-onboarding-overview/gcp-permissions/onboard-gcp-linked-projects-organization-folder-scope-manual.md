---
title: >-
  Onboarding of GCP Linked Projects (Organization/Folder Scope) - Manual
  Approach
excerpt: ''
deprecated: true
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: Settings
---
## Overview

This section guides you through how to onboard a **Google Cloud Platform (GCP) Linked Project with Organization/Folder scope** into Test Customer 1.

## Pre-onboarding

There are certain prerequisites that need to be set up in your GCP project before it can be onboarded into Test Customer 1.

1. We need to onboard a GCP Billing account before proceeding to onboard the Linked project.
2. All the costs will be fetched from the billing account and the metadata sync for all the projects linked to this billing account will take 24 hours to be completed.

> 📘 Note:
>
> * The sync of the cost data will take **24 hours** to reflect in Test Customer 1.
> * We will be able to onboard the linked project account only **after** the sync is completed.

## Permissions

The following permissions must be configured in your GCP Project before onboarding.

### *API access:*

* Enable API Access for Cloud Resource Manager API, Security Command Center API, Recommender API, Cloud Pub/Sub API, Organization Policy API, Compute Engine API, Cloud SQL Admin API, and Monitoring API in the *API & Services – Library* screen.

### *User account permissions:*

<UL>
<li>A user account must be created with the following permissions:</li>
<UL style="list-style-type:circle;">
<li><b>For Assessment:</b> Viewer (Read only).</li>
<li><b>For Assessment + Governance:</b> Organization Administrator/Security Admin (View and Modify).</li>

</UL>
</UL>

### *Service account permissions:*

Assign the following permissions at the **Organization** level for the service account which was created earlier as part of onboarding of a billing account.

**For Assessment: Viewer at Organization level (Read only).** 

**For Assessment + Governance:**

* Viewer (Read only)
* Security Center admin editor
* Pub/Sub Admin
* Monitoring editor
* Logs Configuration writer
* Compute Admin

**Security Command Center Access** is required for configuring security vulnerabilities assessment and compliance.

**Operations and Inventory Access** is required for creating activity templates and alerting configurations through logging and pub/sub based on the utilization data.

**Compute Admin Access** is required for running most of the templates and blueprints from the Test Customer 1 marketplace.

> 📘 Note:
>
> In the future, if there are any operations-related activities which need more permissions, please grant the service account the necessary permissions.

> 📘 Note:
>
> If threats and advanced security health analytics policies are required then the **Security Command Center premium tier** needs to be enabled.

## Retrieving Onboarding Information from GCP Console

Based on the authentication protocol being used in Test Customer 1, the following information must be retrieved from the GCP console:

### 1. Service Account Based:

A service account must be created in your GCP Project. You need to create a service account key and download it as a JSON file. Also, *Project ID / Folder ID* must be retrieved to onboard a GCP Project or GCP folder.

#### *How to Download the Credentials File (JSON):*

1. Navigate to the *Credentials* screen.
2. Click **Create credentials** and select **Service account**. The *Create service account* page appears.
3. Provide the necessary details to create a service account: *Name*, *ID*, *Description*.
4. Click the **Create** button.
5. Click **Select a role** to select the required roles.
6. Click the **Continue** button.
7. Click **Create key**.
8. Select **JSON** as the *Key type*.
9. Click the **Create** button. A JSON key file will be downloaded.
10. Click **Done**.

#### Project ID:

Refer to the steps in the [*Project ID*](#project-id) topic of the *OAuth2 Based* section above. 

Provide the JSON and *Project ID* while onboarding the GCP Project in Test Customer 1 when using the *Service Account* option.

### 2. OAuth2 Based:

The following values must be generated/copied from your GCP Project and configured in Test Customer 1.

#### *Client ID & Client Secret:*

1. Login to the GCP console.
2. Navigate to the *Credentials* screen.
3. Click **Create credentials** and select **OAuth client ID**.
4. Select **Web application** in the *Application type* field.
5. Specify the following URI in the *Authorized redirect URIs* by clicking the **Add URI** button: `<https://corestack.io/`>.
6. Click the **Create** button. The **Client ID** and **Client secret** values will be displayed.

#### *Scope:*

The OAuth 2.0 scope information for GCP project is: `<https://www.googleapis.com/auth/cloud-platform`>.

#### *Project ID:*

The project ID is a unique identifier for a project and is used only within the console.

1. Navigate to the *Projects* screen in the GCP console.
2. The **Project ID** will be displayed next to your GCP project in the project list.

#### Redirect URI:

The following redirect URI that is configured while creating the client ID and client secret must be used: `<https://corestack.io/`>.

#### Authorization Code:

The authorization code must be generated with user consent and required permissions.

1. Construct an URL in the following format: `<https://accounts.google.com/o/oauth2/auth?response_type=code&client_id=><Client ID>&redirect_uri=<Redirect URI>&scope=<https://www.googleapis.com/auth/cloud-platform&prompt=consent&access_type=offline`>
2. Open an InPrivate or Incognito/Private mode browser window and access the above URL.
3. Login using your GCP credentials.
4. The page will be redirected to the Redirect URI, but the address bar will have the **Authorization Code** specified after `code=`.

> 📘 Note:
>
> The values retrieved in the earlier steps can be used instead of `<Client ID>` and `<Redirect URI>` specified in the URL format.

Copy these details and provide them while onboarding your GCP Project into Test Customer 1 using *OAuth2* option.

#### *Project ID/Folder ID:*

The **Project ID** or **Folder ID** is a unique identifier for a project or folder in GCP respectively. To retrieve a *Project ID* or *Folder ID*, perform the following steps: 

1. Login to the GCP console. 
2. Click the **Select from** drop-down menu at the top of console. The *Select from* screen appears. 
3. Search for the project or folder that you want to onboard in the *Search projects and folders* field. The required project or folder will be displayed in the list. 
4. The **Project ID** or **Folder ID** will be displayed next to your GCP project or folder in the list. 

Provide the JSON and *Project / Folder ID* while onboarding the GCP Project in Test Customer 1 using *Service Account* option.

## Onboarding

The following steps need to be performed to onboard a GCP Linked Project:

1. Click the **Add New** button in the Test Customer 1 dashboard and select **Single Account**.
2. Click **Start Now**.
3. Select the **GCP** option in the *Public Cloud* field.
4. Click the **Get Started** button.
5. Select the required option in the *Access Type* field. The options are: **Assessment** and **Assessment + Governance**.
6. Select the **Linked Project Account** option in the *Account Type* field.
7. Select the required option in the *Authentication Protocol* field. The options are: **OAuth2** and **Service Account**.
8. Click **Next**.
9. Provide the necessary details (*Client ID, Client Secret, Scope, Project ID, Redirect URI,* and *Authorization Code* **OR** *Hierarchy Scope, Project ID/Folder ID, Credentials File (JSON)*) explained in the *Pre-onboarding* section based on the option selected in the *Authentication Protocol* field.

If the **Service Account** option is selected in the *Authentication Protocol* field, the *Hierarchy Scope* field will be available and must be configured as follows:

10. In the *Hierarchy Scope* field, select the required option based on your need as explained below. The options are: **Project, Folder,** and **Organization**.
    1. **Project:** This option will enable a specific GCP project to be onboarded. Specify the ID of the GCP Project in the *Project ID* field. 
    2. **Folder:** This option will enable the GCP projects that are available within a *Folder* (departments or teams within an organization) in GCP to be onboarded. Specify the ID of the GCP folder in the *Folder ID* field. 
    3. **Organization:** This option will enable all the GCP projects that are available within an *Organization* in GCP to be onboarded.
       > 📘 Note:
       >
       > GCP Projects must have access to the specified *service account*. While onboarding a *Folder* or *Organization* from GCP, only the GCP Projects that have access to the specified *service account* will be onboarded.

11. Click the **Validate** button.

12. The **Advanced Settings** section will be displayed with additional fields (*Name, Master Account,* and *Scope*).

13. Modify the pre-populated name of the account in the *Name* field, if required.

14. Select the required account in the *Master Account* drop-down list.

15. Select the required option in the *Scope* field. The options are: **Account, Private,** and **Tenant**.

16. Click the **I'm Done** button.

After completing the previous steps, the GCP Project will be onboarded successfully into Test Customer 1. Any relevant insights and information about the resources available in the GCP Project will be populated under each of the cloud governance pillars available in Test Customer 1.

## Monitoring and Logging Agent Metrics

When you install Cloud Monitoring and Cloud Logging agents on your virtual machine (VM) instances, they transmit data for the metric types listed below for monitoring:

### Redis

* clients/blocked
* clients/connected
* commands/calls
* commands/total\_time
* commands/usec\_per\_call
* keyspace/avg\_ttl
* keyspace/keys
* keyspace/keys\_with\_expiration
* persistence/rdb/bgsave\_in\_progress
* replication/master/slaves/lag
* stats/memory/maxmemory
* stats/memory/system\_memory\_usage\_ratio
* stats/memory/usage
* stats/memory/usage\_ratio

### Load\_Balancing

* https/backend\_latencies
* https/backend\_request\_bytes\_count
* https/backend\_request\_count
* https/backend\_response\_bytes\_count
* https/frontend\_tcp\_rtt
* https/internal/backend\_latencies
* https/internal/request\_bytes\_count
* https/internal/request\_count
* https/internal/response\_bytes\_count
* https/internal/total\_latencies
* https/request\_bytes\_count

### Cloud\_Filestore

* nfs/server/average\_read\_latency
* nfs/server/average\_write\_latency
* nfs/server/free\_bytes

To view *Redis* metrics, click **Operations**, then **Monitoring & Alerts**.

![](https://files.readme.io/792dcdf-Redis.png "Redis.png")

To view *Load\_Balancing* metrics, click **Operations**, then **Monitoring & Alerts**.

![](https://files.readme.io/27e4145-Load_Balancing.png "Load_Balancing.png")

To view *Cloud\_Filestore* metrics, click **Operations**, then **Monitoring & Alerts**.

![](https://files.readme.io/e4d5ea4-Cloud_Filestore.png "Cloud_Filestore.png")
