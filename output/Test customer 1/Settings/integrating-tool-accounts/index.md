---
title: Integrate Tools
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

There are various tools available in the marketplace supported by the platform that can help enhance the cloud governance experience. This user guide will cover the steps to integrate tool accounts into the platform.

# Integrate a New Tool Account

Perform the following steps to integrate a new tool account:

1. Access the platform.

2. On the left menu bar, click **Settings > Integrate Tools** to view a list of the available tool account types to onboard.

   <Image align="center" className="border" border={true} src="https://files.readme.io/dcf2980-d4.png" />

> 📘 Note:
>
> Alternatively, you can also access this starting page for integrating new tool accounts from the **Integrated Tools Dashboard** (*Governance > Account Governance > Integrated Tools*) by selecting the **Onboard Now** button on that page.
>
> Similarly, you can also access the *Integrated Tools Dashboard* anytime by selecting **Manage Tool Accounts** from the *Settings > Integrate Tools* page.

3. Hover the mouse over the tool that needs to be integrated and click **Add New**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/d078163-b1.png" />

The **Prerequisites** section appears.

4. In the **Select Cloud Account Scope** field, select one of the following options and click **Next**:

   * **Tenant:** If you select this option, then the cloud account will only be available in the tenant it is onboarded to.
   * **Account:** If you select this option, then the cloud account will be available in all tenants under your platform account.

     <Image align="center" className="border" border={true} src="https://files.readme.io/0b50a9f-b6.png" />

The **Add & Validate Credentials** section appears.

5. In the **Add & Validate Credentials** section, fill the following fields:
   * In the **Username** box, type the name of the user.
   * In the **Personal Access Token** box, type the personal access token.
   * In the **Auth URL** box, type the authentication URL.
   * In the **Organization** box, type the name of the organization.
   * Click **Validate**. If an error occurs while validating the credentials, then click Re-Validate.
6. Click **Next**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/02bfffc-b7.png" />

The **Basic Settings** section appears.

7. In the **Basic Settings** section, fill the following fields:
   * In the **Account Name** box, type the tool account name.
   * In the **Description** text box, type a description for the account.
   * Select the **Private Policy** checkbox.
8. Click **Next** to go to the **Advanced Settings** section, which is the optional section to be filled or click **Finish**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/018c0e3-b8.png" />
9. In the **Advanced Settings***(Optional)* section, fill the following fields:
   * To add custom tags, in the **Key** box, type the custom key, in the **Value** box, type the custom value, and then click **Add Tag**.
   * Click **View Master Account/Tenant Tags**. In the **Custom Tags** dialog box, select the required tags, and click **Insert Selected Tags**. The selected tags will be added for the new tool account that will be integrated.
10. Click **Finish**.

    <Image align="center" className="border" border={true} src="https://files.readme.io/5c7e517-a6.png" />

The new tool account is now integrated. You can see the newly added tool account under the tool name it is integrated to.

For example, if you are integrating an Azure DevOps tool account, then after the account is integrated successfully, the newly added account will show under the category DevOps.

> 📘 Note:
>
> Accounts that have the products **CloudsOps** and **SecOps** enabled during onboarding, the **CloudsOps** and **SecOps** tabs in the **Cloud Account Governance** page will not show settings for the tools Azure Sentinel and Tenable Nessus. In order for the user to add tool accounts, they would need to go to the **Settings** menu and edit the tool account details to make any changes.
