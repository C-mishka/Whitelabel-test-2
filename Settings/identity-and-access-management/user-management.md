---
title: Users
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
## Overview

By default, the account you have signed up has the "Account Admin" role and can create multiple users within the tenant. Users can be assigned one or more roles. Based on the roles mapped, the user(s) will have the super-set of access to the functions and actions. As the Account Admin, you can also create custom roles if required and define granular level of access to functions and actions. Read more on this in Role-Based Access section.

## Navigation

On the left navigation pane of the platform, click **Settings > Identity and Access Management > Users** and go to the **Users** tab. The **User Management** screen will be displayed and it allows you to create and manage users. There are 4 sub-tabs available in the **User Management** screen: All, Active, Suspended, and Registered.

1. **All:** All the users available under the tenants will be listed.
2. **Active:** Users that are currently in active state will be listed.
3. **Suspended:** Users that are currently suspended will be listed.
4. **Registered:** Users that have been created, but to be activated yet will be listed.

## Creating a New User

The following steps need to be performed to create a new user in the platform:

1. On the left navigation pane of the platform, click **Settings > Identity and Access Management > Users**.  
   This leads to a page displaying all the user IDs already in the system.

<Image align="center" border={true} src="https://files.readme.io/ca5d0ef-Picture_3.png" title="Picture 3.png" className="border" />

2. Click on the “**+**” icon to create a new user.

<Image align="center" border={true} src="https://files.readme.io/132de57-Picture_4.png" title="Picture 4.png" className="border" />

3. The following page will be displayed. You will need to update the fields here to create a new user.

<Image align="center" border={true} src="https://files.readme.io/dba538c-Picture_5.png" title="Picture 5.png" className="border" />

4. Provide the following details to create the user.

| **Field**                    | **Description**                                                                                                                                                                                                                                                                                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **First Name**               | Specify the first name of the user. It is an optional field.                                                                                                                                                                                                                                                                                                                          |
| **Last Name**                | Specify the last name of the user. It is an optional field.                                                                                                                                                                                                                                                                                                                           |
| **Email Address**            | Specify the email address to which all the notifications to be sent.                                                                                                                                                                                                                                                                                                                  |
| **Username**                 | Specify the unique username for the user to login with.                                                                                                                                                                                                                                                                                                                               |
| **Timezone**                 | Select the time zone in which the user would be present for capturing the time stamp in the portal.                                                                                                                                                                                                                                                                                   |
| **Preferred Language**       | Select the language the user will want the options to be displayed in within the portal.                                                                                                                                                                                                                                                                                              |
| **Tenants**                  | You can add multiple roles for different tenant accounts for a user. Select a tenant in the Tenants drop-down list and select the required roles in the 'Select one or more roles' field. Click on 'Add to User' button to map the selected tenant-roles combination for the user. Multiple such tenant-roles combinations can be assigned for a user using the 'Add to User' button. |
| **Password**                 | The default password generated using which the user needs to log in for the first time. <br /> <i>**Note:** Password length should be of 8 characters with at least 1 special character ( _ $ ^ @ * ! # & . ) present. Also, starting character must be alphanumeric.</i>                                                                                                             |
| **Tenants**                  | You can add multiple roles for different tenant accounts for a user. Select a tenant in the Tenants drop-down list and select required roles in the 'Select one or more roles' field. Click on 'Add to User' button to map the selected tenant-roles combination for the user. Multiple such tenant-roles combinations can be assigned for a user using the 'Add to User' button.     |
| **Select one or more roles** | Select the roles that must be assigned to the user for a specific tenant.                                                                                                                                                                                                                                                                                                             |
| **Generate API Access**      | Enable the checkbox to generate API Access for the user.                                                                                                                                                                                                                                                                                                                              |

5. Click on the **Create User** button to create the new user.

<Image border={false} src="https://files.readme.io/ad5ed9a-Picture_6.png" title="Picture 6.png" />

6. After the user has been created in the platform, they will receive an email to activate their account. The email contains a link which needs to be clicked to activate the account. This link will be available for 24hrs upon receiving the email; however, if the link is disabled after 24hrs, please coordinate with the admin to resend the activation link.  
   a.	If the user has been created in sandbox, the email would be sent from [noreply@corestack.io.](mailto:noreply@corestack.io.)  
   b.	If the user has been created in production, the email would be sent from [customersucess@corestack.io](mailto:customersucess@corestack.io).

> 📘 Note:
>
> If the SMTP has been configured in the platform, please check with the administrator regarding the ID from which the activation email would be received.

After the account is created, the ID created will be listed under **User Management** screen.

## Managing Existing Users

There are three sections available for each user – **User Information, Tenants-Roles**, and  **API Access** – that provides options to modify relevant user information. You can go to the relevant section to expand it, select a user, and perform the required actions in the respective section.

### User Information Section

This section displays all the details pertaining to a specific user, including – First and Last Names, Email Address, Username, Time Zone, Active/Inactive Status, and Last Login.

1. To edit the information provided for the user, click on the **Edit** icon available in the **User Information** section listed on the right-hand side.
2. To reset the password of the user, click on the **Reset Password** icon.
3. To suspend/reactivate a tenant, click on the **Suspend/Reactivate** icon.
4. To delete a tenant, click on the **Delete** icon.

### Tenants-Roles Section

This section displays the information about all the roles assigned to different tenant accounts for a user.

1. To modify the roles assigned to the user for a specific tenant, click on the **Edit** icon available in this section for the corresponding tenant. Click on **Apply** icon to save the changes.
2. To remove a tenant-roles combination assigned to the user, click on the **Delete** icon.

### API Access Section

The API access keys can be generated in the platform through a user having an _Account Admin_ role.

Perform the following steps to generate and regenerate access key in the platform:

1. On the left navigation pane of the platform, click **Settings > Identity and Access Management > Users**.

   <Image align="center" border={true} src="https://files.readme.io/d453306e54530590e90414dc48669ad571ac0cd97faae781774295a8c0887d99-a1.png" className="border" />

2. Select a user.

3. Expand the **API Access** section and click **GENERATE KEY**.

   <Image align="center" border={true} src="https://files.readme.io/aefb37f321e41c4047995a575ca83bdcd3e7271e437bad4f080b55957e7b4903-a2.png" className="border" />

   A message is displayed confirming that the API access key is generated successfully.

   <Image align="center" border={true} src="https://files.readme.io/3772d96cc1a18586aa3cf796cdcf0f569dd874d77d414c17f8ad49c52862ae96-a3.png" className="border" />

4. To regenerate the access key, expand the **Access Key** section and click **REGENERATE KEY**.

   <Image align="center" border={true} src="https://files.readme.io/a76fcb4a1a691f0f7d93e161e4d488ba5c25dbac1094fd1caaf07d07362bc35a-a4.png" className="border" />

   A dialog box appears asking if you would like to regenerate the key.

   <Image align="center" border={true} src="https://files.readme.io/f3ef87ee2a366d2a6c35b6a310cd60aa648c49acd5257fb2f1b895612e32e744-a5.png" className="border" />

5. Click **OK** to regenerate the access key, else click **CANCEL**.  
   A message is displayed confirming that the API access key is regenerated.

   <Image align="center" border={true} src="https://files.readme.io/6c359927ae7c617120a81ad5e3cda664f579da5f7c65c7778fcae1503d01f501-a6.png" className="border" />

Refer to the sample access key and secret value that is sent through an email to a user.

<Image align="center" border={true} src="https://files.readme.io/016ad9d2f0db7ef69b732870c840fff527f3aa76bf46c580e9511c1758e9e189-a7.png" className="border" />

After the user is terminated or suspended in the platform, the associated user's "Access Key" and "Secret Key" will no longer work. If the user authentication is enabled using SSO, the user will be created in the platform, but the authentication will be done using the user's organization LDAP. After the user is terminated or suspended in the organization LDAP, the user can no longer authenticate to access the platform. In this case, the respective user's "Access Key" needs to be deleted from the platform.

## Adding OKTA Setting

Integration of **OKTA Single Sign-On (SSO)** with Test Customer 1 enables users who have OKTA SSO enabled to access Test Customer 1 directly. This setting does not require any users to be created already in the Test Customer 1 application. With this integration, users are sent invites to access Test Customer 1 and do not need to use a password to sign-in.

After an account master is created, the user designated as **Account Admin/Provider Admin/Delegation Admin** can access Test Customer 1 and enable OKTA settings. Refer to the [Account Management](https://docs.corestack.io/docs/account-management#creating-account-master) user guide to learn how to create a new account master.

Perform the following steps to add the OKTA SSO setting:

1. Navigate to**Settings > Users > Security**.
2. In the **Auth Type** list, click to select **Okta**.

<Image align="center" border={true} src="https://files.readme.io/56b42e8-e14.png" className="border" />

The _**Okta Validate**_ dialog box opens.

3. In the **App Name** box, type the OKTA application name.

4. Select the **Auto Signup** checkbox to access the mapped application automatically.

> 📘 Note:
>
> If the **"Auto Signup"** checkbox is not selected, then the _Account Admin/Provider Admin/Delegation Admin_ must manually invite user(s) to access the account.

3. Click **Validate**.

<Image align="center" border={true} width="300px" src="https://files.readme.io/871639d-c18.png" className="border" />

An authorized user with OKTA SSO settings enabled can now continue with an OKTA sign in (as shown below).

<Image align="center" border={true} src="https://files.readme.io/5884c83-a1.png" className="border" />

## Inviting New Users

An Account Admin can invite users with an email ID to access an account in the product if the admin’s authentication type is set to **SSO**.  Since a user's details are ideally available from the SSO identity provider, providing any additional user details is not required.

> 🚧 Note:
>
> If the **Auth Type** is set to _"Test Customer 1"_ in the **Security** settings, then you'll have to follow the steps in [Creating New User](https://docs.corestack.io/docs/users#creating-a-new-user) to create a new user in Test Customer 1.

> 📘 Note:
>
> An Account Admin can invite a new user using the procedure described in this document if the **Auth Type** is set as **SSO** or **OKTA** in the Test Customer 1 application.
>
> Perform the following steps to enable the SSO authentication setting:
>
> 1. As an Account Admin, go to **Settings > Account > Security**.
> 2. In the **Auth Type** list, select **SSO (of an Identity Provider)**, and save the changes. This option allows the Account Admin to invite a user to the product.
> 3. If the Account Admin sets the **Auth Type** as **Test Customer 1** or any option other than SSO, they can go ahead with the existing method of creating a new user by filling in all required details: first name, last name, email address, username, time zone, preferred language, tenant, roles, etc.

The **OKTA** setting must be enabled to invite a new user to access Test Customer 1. Refer to [Adding OKTA Setting](https://docs.corestack.io/docs/user-management#adding-okta-setting) and follow the steps to make the necessary settings changes.

Perform the following steps to add a new user through invitation:

1. Navigate to **Settings > Users.**

<Image align="center" border={true} src="https://files.readme.io/f038769-e15.png" className="border" />

2. To add a new user, in the **Users** tab, click the **plus (+)** icon.

<Image align="center" border={true} src="https://files.readme.io/03001fc-e16.png" className="border" />

A dialog box opens. The Account Admin/Provider Admin/Delegation Admin must fill all the details to invite a new user to an account.

3. In the **Email Address** box, type the email address of the user(s) that needs to be added for an account. You can type multiple email addresses.
4. In the **Tenant** list, click to select a tenant and then click **Apply**.
5. In the **Role** list, click to select the role and then click **Apply**. Multiple options can be selected here.
6. Click **Add**.
7. Repeat steps **4, 5, and 6** to add other tenants and roles for a user.
8. Click **Invite User(s)**.

<Image align="center" border={true} width="300px" src="https://files.readme.io/b64a248-a12.png" className="border" />

The tenant details and their mapped roles are displayed in the **Tenants, Roles** section.

<Image align="center" border={true} src="https://files.readme.io/8a4e004-a2.png" className="border" />

* You can click the **Edit** icon to modify tenant roles if needed, then click **Apply** to save your changes.

<Image align="center" border={true} src="https://files.readme.io/c027cff-e17.png" className="border" />

* To delete the access for a tenant from a user profile, click the ‘**X**’ symbol.

## Assigning Tenants and Roles for Existing User Profiles

A Provider Admin/Account Admin can assign one or more tenants for an existing user profile and add roles for each tenant. Multiple roles can be assigned for a tenant, and it can be modified anytime.

To assign tenant and roles for an existing user profile, perform the following steps:

1. In the **Tenants, Roles** section, click the **plus (+)** symbol.

<Image align="center" border={true} src="https://files.readme.io/05e09be-e18.png" className="border" />

A dialog box is displayed.

2. In the **Tenant** list, select a tenant, and click **Apply**.
3. In the **Roles** list, click to select roles and then click **Apply**. Multiple roles can be selected.
4. Click **Add**.
5. Repeat the above steps to assign more tenants.
6. Click **Assign Tenant(s) & Role(s).**

<Image align="center" border={true} width="300px" src="https://files.readme.io/85b4a13-a18.png" className="border" />

> 📘 Note:
>
> * To delete a tenant and their roles, a user can click **X** and then click **OK** on the dialog box that displays.
> * To edit an existing tenant and their roles, click the **pen** icon, select the roles for the selected tenant, and in the end of the section, click the **tick** symbol.

## Delegating Customer Account

An existing user who is part of one account master can be delegated as a user to another account. The delegated account will also need to be assigned with tenants and roles.

Perform the following steps to delegate a customer account:

1. In the **Users** tab, select a user. Then click to expand the **Delegated Account Masters** section.

2. In the **Delegated Account Masters** section, click the **plus (+)** icon.

<Image align="center" border={true} src="https://files.readme.io/ac20626-e5.png" className="border" />

3. In the _**Assign User to Customer Account**_ dialog box, perform the following:
   * In the **Customer Account** list, click to select the delegated account name, then click **Apply**.
   * In the **Tenant** list, click to select the tenant for the selected account, then click **Apply**.
   * In the **Role** list, click to select the roles, then click **Apply**. Multiple options can be selected here.
   * Click **Add**.
   * Click **Assign User**.

<Image align="center" border={true} width="400px" src="https://files.readme.io/06b8f45-c24.png" className="border" />

The **Delegated Account Masters** section shows the details of delegated account -- That is, for a particular user, you can view the account they are part of, along with tenants and roles.

This process can be used to add multiple accounts to a single user.

<Image align="center" border={true} src="https://files.readme.io/e1743de-e6.png" className="border" />
