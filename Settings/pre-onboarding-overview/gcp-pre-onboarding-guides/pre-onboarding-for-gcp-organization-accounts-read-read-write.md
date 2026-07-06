---
title: Pre-Onboarding for GCP Organization Accounts (Read/Read-Write)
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

Before onboarding a GCP billing project with Read or Read-Write permissions into the platform, there are some pre-onboarding steps that need to be followed.  

These begin with retrieving the **Organization ID** and **service account email address**. After that, users must access the **Cloud Shell Terminal in GCP**, navigate to the appropriate directory, and run a few scripts – as explained in the steps provided below.  

After the successful execution of these scripts, users can proceed with onboarding the GCP Organization account into the platform.  

> 📘 NOTE:
>
> Before going ahead with the organization onboarding process, ensure to complete the billing account onboarding pre-requisites. Refer to this guide for more details -- [https://docs.corestack.io/docs/onboarding-a-gcp-billing-account-with-terraform](https://docs.corestack.io/docs/onboarding-a-gcp-billing-account-with-terraform)

# Pre-Onboarding Steps

Perform the following pre-onboarding steps:  

## Retrieve the Organization ID

First, users will need to get the organization ID from the hierarchy. 

Refer to the image below for guidance on where to find this in GCP -- under the **ID** column beside the organization you want to onboard.

<Image align="center" className="border" border={true} src="https://files.readme.io/e466ca2805c01b80885ee991d2a5b65e0176bbf5093bd892a1410a1f229e9097-Pic1.png" />

After you get the organization ID, we suggest copy/pasting the details into a notepad so it's easier to use it when prompted in the platform.

## Retrieve the Service Account Email

Perform the following steps to retrieve the service account email: 

1. Navigate to the billing project.
2. To get the service account that you had created to onboard the billing project into the platform, navigate to **IAM > Principal** column.

   <Image align="center" className="border" border={true} src="https://files.readme.io/83df9c82a3d7dd04b73f2458715bbb6e0bf368e472ebcdc39148dd5d19ddf07a-Pic2.png" />

   Again, we suggest pasting the service account email into a notepad so that you can easily access this information when prompted. 

## Run Scripts in the GCP Cloud Shell Terminal - Change Directory

On the **Cloud Shell Terminal** screen in GCP, switch the directory using the below command(s):  

### For Read-Only Permissions:

* For **Read only** permission: `cd Onboarding_Templates/GCP/Assesment-module-org/core` 

<Image align="center" className="border" border={true} src="https://files.readme.io/ccd0dc8191308ff2bbd7b91dfe911ec91438f6f9c039dcd5d0ff0f5d3e2e948e-image.png" />

### For Read-Write Permissions:

* For **Read-Write** permission: `cd Onboarding_Templates/GCP/Assesment+gov-module-org/core`

<Image align="center" className="border" border={true} src="https://files.readme.io/61e0022038353622de7da40e37f54e6fd6773ce84d09312a889cdfe1ea5016ef-image.png" />

## Run Scripts in the GCP Cloud Shell Terminal - Add IDs and Execute Script

Next, on the **Cloud Shell Editor** screen, run this command: `sh run.sh`

A message is displayed asking if you have the **Organization-Level Security Admin Role** and **Service Usage Admin** permissions that is required to successfully run the script. 

In the command prompt, type **yes** or **no**.

<Image align="center" className="border" border={true} src="https://files.readme.io/b1831080608b28b27710aded19284bfe4d46751bd00e23147e7347ae56a70774-Pic4.png" />

* If you type **no**, the script will exit without executing it. 
* If you type **yes**, then you will get prompts to enter the Organization ID and service account email. 

Enter the **Organization ID** and **service account email** from the notepad where you had pasted these details earlier.

<Image align="center" src="https://files.readme.io/4ed5de245a951e09989fdab6739641765e2898e9dcc6880611c53f166ca8165b-Pic5.png" />

A message is displayed asking if you have assigned predefined role to successfully run the script. 

* In the command prompt, type **yes**.

<Image align="center" className="border" border={true} src="https://files.readme.io/4b0cdc86df8d8fb5acb55107002aa66b540e458371d5c818ff10c0a75c4c02b0-Pic7.png" />

<Image align="center" className="border" border={true} src="https://files.readme.io/154810e49a44e2e242379060e7a43266f0128d6332439442a94ce13468f2dc30-Pic8.png" />

## Run Scripts in the GCP Cloud Shell Terminal - Final Steps

After the script execution is successful, **run the following commands**:

`cd .. `\
`cd GCP_Proj_Org_API_Enabler/ `\
`sh run.sh`

<Image align="center" className="border" border={true} src="https://files.readme.io/ac24393684626653b9b8f8f78517c385fed61fe1a331cceeae52ac2c861a0e26-Pic9.png" />

Enter the **Organization ID** when prompted.

<Image align="center" className="border" border={true} src="https://files.readme.io/2072baa308fe205fb52092c6de2c90ebd9f9dd13ff8f43679e7648bd56a43504-Pic10.png" />

After the successful execution of the script, you can **proceed with GCP account onboarding** in the platform.
