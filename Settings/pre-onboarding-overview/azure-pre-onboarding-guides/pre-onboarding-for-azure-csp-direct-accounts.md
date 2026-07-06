---
title: Pre-Onboarding for Azure CSP Direct Accounts
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: how-to-onboard-an-azure-csp-direct-account
      title: How to Onboard an Azure CSP Direct Parent Account
category:
  uri: Settings
---
# Introduction

This user guide will explain how to perform the pre-onboarding steps required for onboarding an Azure CSP Direct account into the platform.

# Pre-onboarding

There are certain pre-requisites that need to be set up in your Azure CSP Direct Parent Account before it can be onboarded into the platform. 

Onboarding an Azure CSP Direct Parent Account allows you to discover and onboard the Azure CSP Subscriptions and Azure CSP Customer accounts available within the specific Azure CSP Direct Parent Account. Also, new Azure CSP Customer accounts can be created under an onboarded Azure CSP Direct Parent Account from the platform itself. 

**Once the CSP Direct Parent Account is onboarded, you will need to onboard each CSP Subscription afterwards.**

Based on the authentication type you choose while onboarding the Azure CSP Direct Parent Account, the following information must be retrieved from the Azure console. 

## 1. App-only Based

The following values must be generated/copied from your Microsoft Partner Dashboard (`partner.microsoft.com`) and configured in the platform. 

1. Login to the Microsoft Partner Dashboard using a **global admin** account: [https://partner.microsoft.com](https://partner.microsoft.com).
2. Select **Account Settings** in the **Settings** menu in the top right (Gear Symbol). 
3. Select **App management** in the *Account Settings* screen. 
4. If you do not already have an existing app, add a new **web app**. 
5. If you have an existing web app, click **Add key** button. 
6. Copy the app registration information such as *Application ID* and *Application Secret*. 

You can retrieve the **Tenant ID** (*Microsoft ID*) from the *Azure AD Profile* screen in the Microsoft Partner Dashboard. 

Copy all these details (*Tenant ID, Application ID,* and *Application Secret*) and provide them while onboarding your Azure CSP Direct account into the platform using *App-only* based authentication. 

## 2. Authorization Code Based

### User account permissions (only for Authorization Code based):

The following permissions must be configured in your Azure CSP Direct Account before onboarding. 

<UL>
<li>You must login as a <i>Global Admin</i> into the Partner Center and create a user for Partner Center with the following privileges:</li>
<UL style="list-style-type:circle;">
<li><b>Billing Admin:</b> To view rates, usage, and invoice details.</li>
<li><b>Sales Agent:</b> To create and manage customers and their subscriptions.</li>
</UL>
<li>A secure application registered with necessary API permissions should be provided.</li>
</UL>

To enable API access for your Azure CSP Direct account: 

1. Navigate to **API permissions** from the *Overview* screen. 
2. Click **Add a permission**. The *Request API permissions* screen appears. 
3. Search for **Microsoft Partner Center API** in the *Request API permissions* screen. 
4. Select **Microsoft Partner Center API** and enable **user\_impersonation** checkbox. 
5. Set the *Delegated Permissions* to **Partner Center**. 
6. Click **Add permissions**. The *Configured permissions* screen appears. 
7. Click **Grant admin consent**. 

The following values must be generated/copied additionally along with the other information while onboarding an Azure CSP Direct account using *Authorization Code* option. 

### Redirect URI:

The following redirect URI that is configured while registering an application to generate the application ID must be used: `http://localhost/`

### Authorization Code:

1. Construct an URL in the following format:\
   `https://login.microsoftonline.com/<Tenant ID>/oauth2/authorize?client_id=<Client ID>&redirect_uri=<Redirect URI>&response_type=code&prompt=admin_consent`
2. Open an *InPrivate* or *Incognito* mode of browser window and access the above URL.   
3. Login using your *Admin (GA + Admin Agent)* credentials and accept when prompted. 
4. The page will be redirected to the *Redirect URI*, but the address bar will have the **Authorization Code** specified after `code=`. 

> 📘 Note:
>
> The values retrieved in the earlier steps can be used instead of `<Tenant ID>`, `<Client ID>`, and `<Redirect URI>` specified in the URL format.

Copy and provide these details additionally in the platform while onboarding your Azure CSP Direct account using *Authorization Code* based authentication.

## Enabling API Access

Complete the following steps to ensure that the platform APIs can allow access to your billing data.

Navigate to the **Microsoft Entra** home page and select the application created for onboarding into the platform under the **App registrations** section.

<Image align="center" className="border" border={true} src="https://files.readme.io/b0c935df8b16bb839a3b3674da517d8c632f363d79fd1fc2739aad0e9cc4045c-f6042267-9585-41bd-be90-dabb789ddad7.png" />

Grant the necessary permissions by selecting "**Add a permission**" under the *API permissions* section.

<Image align="center" className="border" border={true} src="https://files.readme.io/e0ed5d26afd8a65ab43f4ab69d04d2317f8562bed4fade976239adbda75c0d30-e4e7a666-9283-42f7-a3bb-ee3516bc8ac5.png" />

Select **Microsoft Graph** and ensure the permission type is set to "*Application*," then choose the "*PartnerBilling.Read.All*" option.

<Image align="center" className="border" border={true} src="https://files.readme.io/bb9fbcff80347e69a9d28c92ed1ce71d4f606bd07190cef203b61867f79e1bc2-478051bc-d72c-4b4e-b8bb-dbb587cdad5e.png" />

By completing these steps, you will ensure that your application has the required access to partner billing data.
