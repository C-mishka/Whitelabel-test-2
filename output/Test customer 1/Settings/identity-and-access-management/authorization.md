---
title: Authorization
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
# Overview

In addition to accounts created in Test Customer 1, an admin with Azure AD access or an LDAP on-premises account can access the platform. Once the admin user is logged in, any user available under the corresponding admin account can login to the platform and the user will be assigned under the same admin account.

Users can access the platform as per the authentication type assigned to them. Users must contact their administrator or a CSM to configure their authorization type for the domain, except for the authentication type **Azure Active Directory**.

## New Authorization Configuration

Perform the following steps to add access configuration for users:

1. In the platform, on the left navigation pane, go to **Settings > Identity and Access Management > Authorization**. The **Authorization** tab shows the list of authentication types that are configured for various users.
2. To add a new access configuration for users, click **Create New Configuration** or click **Add New** (whichever option appears).
3. In the **Authentication Type** list, select the type of authentication that users can use to access the platform and click **Apply**.
   > 📘 Note:
   >
   > The authentication type **Azure Active Directory** is configured automatically, but to go ahead with other authentication types (**Test Customer 1, ADFS, Okta, OneLogin**, and **OpenID Connect**), users must contact the CSM or an administrator.
4. In the **Domain Name** box, type the name of the domain.
5. Select the checkbox to enable auto sign-in for the domain added above. If this option is enabled, then in the **Select Tenants** list, select the tenants who can access the domain name specified above and then click **Apply**.
6. Click **Add**. The added configuration appears on the right side of the screen. You can click the bin icon to remove an existing domain configuration.
7. Repeat steps 3 to 6 to add another domain configuration.
8. Click **Save Configuration**.

<Image align="center" border={true} src="https://files.readme.io/4616bd24504590cb4b681af0616cfddf26ed1e1b424aedfc323e5276c4648011-z1.png" className="border" />

## Azure Account SSO Login

The authentication type Azure Active Directory is applicable for SSO access related to Azure accounts.

The following steps need to be performed to login using a Microsoft Azure account:

1. Click the **Microsoft Azure Account** button in the platform login page.

   <Image align="center" border={true} src="https://files.readme.io/a01d2f603d63edbb4d7c356866b1b3e176519896ee91cc4a911d0c6b50518182-p3.png" className="border" />
2. Provide the email address associated with your Microsoft Azure account.

   <Image align="center" border={true} src="https://files.readme.io/947d5335f15ee48dab91dfd77088d1b320c7eaece2af34a7d0a063bab5161b4f-p2.png" className="border" />
3. Click **Proceed to Azure Login** button. You will be redirected to the Azure portal.
4. Provide your Azure portal password when prompted.
5. Click the **Sign in** button.
6. Upon successful authentication of the password, it displays the permissions requested by the platform from Azure AD (it will be available only for admin account). Click the **Accept** button.

The user will now be able to access the platform account they are onboarded to. If the user is not registered, then they will get a message on the screen stating user not found and they must contact the CSM to proceed further.

After the Azure AD is successfully set up, all the users available under this Azure AD admin account can login into the platform using SSO.

<Image align="center" border={true} src="https://files.readme.io/40a77edee14b8f93999d6d91f9843ff0717939a85083df2900cf9a113011124c-p1.png" className="border" />

## LDAP On-Premises SSO Login

The following steps need to be performed to login using the LDAP on-premises credentials.

1. Click on **LDAP On-Premise** option in the platform login page.
2. Provide the email address associated with your LDAP admin account in the Business Email field.
3. Click on **Proceed to LDAP Login** button. You will be redirected to LDAP authentication.
4. Provide your LDAP password when prompted.
5. Click on **Sign in** button.
6. Upon successful authentication of the password, it displays the permissions requested by the platform from LDAP admin account (It will be available only for admin account). Click on **Accept** button.
7. Once logged into the platform, a new Project / Account will be created in the platform with your LDAP admin account's email address as username.

The LDAP SSO login mechanism works similar to the Azure AD. After the LDAP admin account AD is successfully set up, all the users available under this LDAP admin account can login to the platform. The user will be assigned under the same project / account that is created earlier for the LDAP admin account in the platform. These users will have restricted access to the platform and will be created with Ops Team member role.

## Multi Factor Authentication

You can login using multi-factor authentication (MFA) for gaining access to the platform.

* Account administrator can enable/disable MFA at account level (tenants and users are part of the account).
* You cannot enable/disable MFA at tenant or user level.

We support multiple-factor authentication through:

* Email
* One time password with Google Auth

### Enable/Disable MFA

To enable/disable MFA for a tenant or specific user, follow these steps:

1. Login to the platform using administrator credentials.

   <Image align="center" alt={983} border={true} src="https://files.readme.io/78a7cd8-MFA2.PNG" title="MFA2.PNG" className="border" />
2. Click **Settings > Account Management > Account Info**.
3. Click **ADVANCE SETTINGS**.

   <Image align="center" alt={1218} border={true} src="https://files.readme.io/89dd012-MFA4.PNG" title="MFA4.PNG" className="border" />
4. In the **Require MFA** field, move the slider towards right to enable this field.
5. Click **SAVE CONFIGURATION**.

   <Image align="center" alt={1215} border={true} src="https://files.readme.io/59e95aa-MFA5.PNG" title="MFA5.PNG" className="border" />
6. Login again to the platform. The MFA window appears.
7. Scan the QR code using preferred authenticator app.
8. Enter the one-time code.

   <Image align="center" alt={966} border={true} src="https://files.readme.io/4a616cc-MFA6.PNG" title="MFA6.PNG" className="border" />
9. Click **Continue**. The dashboard appears.
