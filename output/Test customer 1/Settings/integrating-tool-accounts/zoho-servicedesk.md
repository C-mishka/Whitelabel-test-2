---
title: Zoho ServiceDesk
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

Test Customer 1’s integration with **Zoho ManageEngine with ServiceDesk** enables alerts related to various policies to be generated automatically in Zoho based on how the setup is done. Every alert triggered in the Test Customer 1 application generates a ticket or incident in Zoho ServiceDesk automatically, which users can then view in Zoho ServiceDesk. After the issue related to the ticket is resolved, the open ticket is set to close automatically based on the resolution captured.

To setup this Zoho integration, it’s required for users to be onboarded in the Test Customer 1 application. 

* For **Software-as-a-Service (SaaS)** accounts, an **OAUTH** authentication method is used for account onboarding. 
* For **on-premise** accounts, an **API Key-based** authentication method is used for account onboarding. 

After this, the modules of ServiceDesk are mapped to appropriate people or teams and alerts are set as per your requirements. These alerts are related to Test Customer 1 **policy alerts**, **monitoring alerts**, and **budget alerts**. After alerts are set, user authorization is done appropriately.

# Account Authentication

Perform the following steps to onboard a Zoho ServiceDesk account in Test Customer 1:

1. Login to the Test Customer 1 application and navigate to **Settings > Integrated tools**.\
   **ZOHO\_ServiceDesk** is displayed in the left pane.
2. Click **ZOHO\_ServiceDesk**.\
   Any accounts already onboarded in Test Customer 1 will be listed here.

<Image align="center" className="border" border={true} src="https://files.readme.io/22cd881-a13.png" />

3. To add a new account, click **Add Account**.
4. In the **Account Name** box, type the name of the account.
5. In the **Description** box, type a description for the account.
6. In the **Environment** list, click to select your preferred option.
7. In the **Scope** list, click to select the scope for this Zoho account (**Account**, **Tenant**, or **Private**):
   * **Account:** This refers to a single account.
   * **Tenant:** Tenants are under a single account.
   * **Private:** This refers to a single account user.
8. In the **Account Type** list, click to select **Cloud**.
   * **On-premise:** The user needs to select this option for API Key-based authentication for account onboarding.
   * **Cloud:** The user needs to select this option when the user buys the service license and Test Customer 1 performs the integration using OAUTH authentication method for account onboarding.
9. In the **Auth Protocol** box, type **OAuth 2.0**.
10. In the **Client ID** box, paste the client ID from Zoho API Console. Refer to the topic [Setting Up OAUTH Integration for Cloud Accounts](https://docs.corestack.io/docs/zoho-servicedesk-1#setting-up-oauth-integration-for-cloud-accounts) and perform steps 1-5 to get the client ID.
11. In the **Client Secret** box, paste the ID from Zoho API Console. Refer to the topic [Setting Up OAUTH Integration for Cloud Accounts](https://docs.corestack.io/docs/zoho-servicedesk-1#setting-up-oauth-integration-for-cloud-accounts) and perform steps 1-5 to get the client secret code.
12. In the **API Version** list, select the appropriate version of Zoho ServiceDesk.
13. In the **Authentication Code** box, paste the authentication code. Refer to the topic [Setting Up OAUTH Integration for Cloud Accounts](https://docs.corestack.io/docs/zoho-servicedesk-1#setting-up-oauth-integration-for-cloud-accounts) and perform steps 1-9 to get the authentication code.
14. In the **Data Center** list, click to select the data center location. Refer to the table below for help identifying the data center region.

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Data Center
      </th>

      <th>
        API Domain URL
      </th>

      <th>
        Accounts Server URL
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        UNITED STATES
      </td>

      <td>
        <div style={{display: "inline"}}>https://sdpondemand.manageengine.com</div>
      </td>

      <td>
        <div style={{display: "inline"}}>https://accounts.zoho.com</div>
      </td>
    </tr>

    <tr>
      <td>
        JAPAN
      </td>

      <td>
        <div style={{display: "inline"}}>https://servicedeskplus.jp</div>
      </td>

      <td>
        <div style={{display: "inline"}}>https://accounts.zoho.jp</div>
      </td>
    </tr>

    <tr>
      <td>
        AUSTRALIA
      </td>

      <td>
        <div style={{display: "inline"}}>https://servicedeskplus.net.au</div>
      </td>

      <td>
        <div style={{display: "inline"}}>https://accounts.zoho.com.au</div>
      </td>
    </tr>

    <tr>
      <td>
        INDIA
      </td>

      <td>
        <div style={{display: "inline"}}>https://sdpondemand.manageengine.in</div>
      </td>

      <td>
        <div style={{display: "inline"}}>https://accounts.zoho.in</div>
      </td>
    </tr>

    <tr>
      <td>
        CHINA
      </td>

      <td>
        <div style={{display: "inline"}}>https://servicedeskplus.cn</div>
      </td>

      <td>
        <div style={{display: "inline"}}>https://accounts.zoho.com.cn</div>
      </td>
    </tr>

    <tr>
      <td>
        EUROPE
      </td>

      <td>
        <div style={{display: "inline"}}>https://sdpondemand.manageengine.eu</div>
      </td>

      <td>
        <div style={{display: "inline"}}>https://accounts.zoho.eu</div>
      </td>
    </tr>
  </tbody>
</Table>

15. Select the disclaimer at the end of the page.
16. Click **Next**.

<Image align="center" className="border" border={true} src="https://files.readme.io/8430ad3-a5.png" />

## Setting Up OAUTH Integration for Cloud Accounts

Users must access the **ZOHO API** console to get the **Client ID** and **Client Secret** code.\
Perform the following steps to configure details for OAUTH integration:

1. Access the website: [https://api-console.zoho.com](https://api-console.zoho.com).

2. Click **ADD CLIENT**.

<Image align="center" className="border" border={true} src="https://files.readme.io/d46fce2-a2.png" />

3. Click **Server-based Applications**.

<Image align="center" className="border" border={true} src="https://files.readme.io/46acbe4-a3.png" />

4. On the **Create New Client** screen, fill the following details:\
   a.	In the **Client Type** list, click to select **Server-based Applications**.\
   b.	In the **Client Name** box, type the name of the client.\
   c.	In the **Homepage URL** box, type the URL *<div style={{display: "inline"}}>[http://localhost](http://localhost)</div>*.\
   d.	In the **Authorized Redirect URLs** box, type *<div style={{display: "inline"}}>[http://localhost](http://localhost)</div>*.\
   e.	Click **CREATE**.

<Image align="center" className="border" border={true} src="https://files.readme.io/24ff370-a4.png" />

5. In the **Client Secret** tab, copy the **Client ID** and **Client Secret**.

<Image align="center" className="border" border={true} src="https://files.readme.io/cc5da54-a7.png" />

> 📘 Note:
>
> Click the square icon to copy the Client ID and the Client Secret Code.

6. To get the authentication code, use the link format shown below and perform the following:

   ```text
   https://<data_center_token_url>/oauth/v2/auth?access_type=offline&response_type=code&client_id=<client_id>&scope=<scopes>&redirect_uri=http://localhost
   ```

   * ***\<data\_center\_token\_url>*:** Based on the data center, paste the account’s server URL (for example, *accounts.zoho.com* is the URL for the data center in the United States).
   * ***\<client\_id>:*** Paste the client ID from the **Client Secret** tab.
   * **\<{user.scopes}>:** Scope can be either the problem module scope or the request module scope, along with the read-only scope.
     * **Read only scope:** *SDPOnDemand.setup.READ*
     * **Problem module scope:** *SDPOnDemand.problems.ALL*
     * **Request module scope:** *SDPOnDemand.requests.ALL*\
       For example, for the problem module account, scope will be read-only scope along with the problem module scope.
       ```
       https://accounts.zoho.com/oauth/v2/auth?access_type=offline&response_type=code&client_id=<client_id>&scope=SDPOnDemand.setup.READ,SDPOnDemand.Problems.ALL&redirect_uri=http://localhost
       ```
       For example, for the request module account, scope will be read-only scope along with the request module scope.
       ```
       https://accounts.zoho.com/oauth/v2/auth?access_type=offline&response_type=code&client_id=<client_id>&scope=SDPOnDemand.setup.READ,SDPOnDemand.Requests.ALL&redirect_uri=http://localhost
       ```

7. After the relevant details are added in the URL format explained above, paste the URL in the address bar of a browser and press the **Enter** key.\
   The Zoho API integration screen displays.

8. Click **Accept**.

<Image align="center" className="border" border={true} src="https://files.readme.io/74f789c-a8.png" />

9. On the next screen, copy only the **Authentication Code** from the address bar of the browser. The authentication code is displayed between ***code= and \&location=***.

<Image align="center" className="border" border={true} src="https://files.readme.io/3d3d215-a9.png" />

The **client ID**, **client secret code**, and **authentication code** generated through this procedure need to be filled in the [Zoho ServiceDesk account onboarding procedure](https://docs.corestack.io/docs/zoho-servicedesk-1#account-authentication).

# Tools Configuration

After the Zoho account is set up with all the relevant details, proceed to the Incident Management tab, where you can select the modules where incident tickets can be viewed and teams/persons who can view the tickets. After this, users must add Test Customer 1 alerts, budget alerts, and monitoring alerts. Based on the alerts that are defined, incidents are triggered accordingly in Zoho ServiceDesk.

Perform the following to complete the Incident Management section and configure alerts:

1. In the **Incident Management** section, in the Site list, click to select an appropriate site or team who will be able to view the incidents.
2. In the **Module** list, click to select the module name where the incident tickets can be viewed in ServiceDesk.\
   If you select **Request Module**, the **Requester** list displays. In the **Requester** list, you need to select the name of the person who will be assigned the incident in ServiceDesk.
3. In the **Assignee** box, type the assignee name.
4. Click the arrow symbol on the upper-right corner to go to the next page.

<Image align="center" className="border" border={true} src="https://files.readme.io/33fdd37-a5.png" />

5. In the **Policy** section, in the **Description** list, select the required options related to mapped issues. The selected descriptions will be displayed in the incident ticket.
6. In the **Incident Title** list, select the appropriate options.
   > 📘 Note:
   >
   > * Click **Check All** to select all the options in the list.
   > * Click **Uncheck All** to clear all the selected options in the list.
7. Click the arrow symbol on the upper-right corner to go to the next page.

<Image align="center" className="border" border={true} src="https://files.readme.io/86990e5-a14.png" />

8. In the **Budget Alerts** section, in the **Description** list, select the required options related to mapped issues. The selected descriptions will be displayed in the incident ticket.
9. In the **Incident Title** list, select all appropriate options.
   > 📘 Note:
   >
   > * Click **Check All** to select all the options in the list.
   > * Click **Uncheck All** to clear all the selected options in the list.
10. Click the arrow symbol on the upper-right corner to go to the next page.

<Image align="center" className="border" border={true} src="https://files.readme.io/d6905cd-a15.png" />

11. In the **Alerts** section, in the **Description** list, select the required options related to mapped issues. The selected descriptions will be displayed in the incident ticket.
12. In the **Incident Title** list, select all appropriate options.
    > 📘 **Note:**
    >
    > * Click **Check All** to select all the options in the list.
    > * Click **Uncheck All** to clear all the selected options in the list.
13. Click the arrow symbol on the upper-right corner to go to the next page.

<Image align="center" className="border" border={true} src="https://files.readme.io/5fe5c9d-a7.png" />

> 📘 Note:
>
> Among the **Policy**, **Budget Alerts**, and **Alerts** sections, if no alert is required to be set in any one of these sections, then navigate to the section where no alert needs to be set and clear the checkbox located at the upper right side of the screen.

<Image align="center" className="border" border={true} src="https://files.readme.io/73bbdd2-a6.png" />

# Account Authorization

The next step in the integration process is to authorize users to access Zoho ServiceDesk as per their role. After authorization is complete, tenants are mapped to the modules and the appropriate Zoho account is assigned – that is, a tenant can access the modules in the Zoho account as per the mapping done for them in Test Customer 1.

1. In the **Assign Roles** section, select the appropriate role.
2. Click **Finish**.

<Image align="center" className="border" border={true} src="https://files.readme.io/0222efd-a8.png" />

Click the account name which is onboarded and view the configuration details.

<Image align="center" className="border" border={true} src="https://files.readme.io/a98865a-a6.png" />

After this, you will have completed all the necessary integration steps for Zoho ServiceDesk in Test Customer 1.

In Zoho ServiceDesk, incident tickets are created automatically for every issue as per the alerts set in the above steps. An authorized user can view the incidents along with an incident description and status. After the issue is resolved, the incident ticket is closed automatically. If the same issue arises again, a new ticket is opened automatically. If the incident ticket remains in an open state without any resolution, then the user can add any notes about the issue.

> 📘 Note:
>
> * Fields marked with **\*** symbol are mandatory to be filled.
> * Contact the Customer Support Team for any assistance required during any phase of the implementation.