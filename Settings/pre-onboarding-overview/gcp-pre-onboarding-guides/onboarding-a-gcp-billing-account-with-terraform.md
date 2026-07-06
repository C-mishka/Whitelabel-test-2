---
title: Onboarding a GCP Billing Account with Terraform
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

As an additional option to onboarding a GCP Billing Account directly in the platform using the built-in onboarding workflow, users can also choose to onboard this type of cloud account using Terraform automation templates.

# Onboarding a GCP Billing Account with Terraform

Perform the following steps to onboard GCP billing account using Terraform:

1. Sign in to the GCP console: [https://console.cloud.google.com](https://console.cloud.google.com).
2. Sign in to your organization’s cloud account with a user ID and a password.
3. Click the icon for **Command Line Interface** as shown in the image below.

<Image align="center" border={true} src="https://files.readme.io/50da334-img3.png" className="border" />

4. On the Cloud Shell Terminal screen, clone the GitHub repository by running the below command in a specific folder.

   ```
   git clone https://github.com/corestacklabs/Onboarding_Templates.git
   ```

<Image align="center" border={true} src="https://files.readme.io/e6dc81c-img5.png" className="border" />

The repo is now downloaded.

5. To switch to a particular directory, use the command provided below.
   ```
   cd Onboarding_Templates/GCP/Billing-account/
   ```

<Image align="center" border={true} src="https://files.readme.io/973050d-img4.png" className="border" />

6. To execute the file, run the command:

   ```
   chmod +x run.sh
   ```

![](https://files.readme.io/d05b2f9-image.png)

7. You need the Project ID which is going to be onboarded as a billing account and can be found in the hierarchy. After you get the Project ID, paste the details in a notepad and use this information when prompted.

![](https://files.readme.io/719eafe-image.png)

8. You will also need the Table ID and the data location later, when prompted. Perform the following steps to retrieve them:  
   a. Click **BigQuery > SQL Workspace.**

![](https://files.readme.io/cb07efe-image.png)

b. On the left panel, click the **arrow icon** to expand the **main project > click the required dataset > click the relevant billing export file.**

![](https://files.readme.io/4ad9822-image.png)

Copy the **Table ID** and **data location**.

![](https://files.readme.io/e3511e1-image.png)

After you get the Table ID and data location, paste the details in a notepad so you can access this information when prompted.

9. On the **Cloud Shell Editor** screen, run the command:

```
sh run.sh
```

> ❗️ Note:
>
> A Project Owner and BigQuery Admin can successfully execute this script. Make sure to assign both of these roles to the user who is executing the script.

A message is displayed asking if you have the Project Owner role and the BigQuery Admin role needed to successfully run the script.

10. In the command prompt, type **yes** or **no**.

![](https://files.readme.io/6160e7d-image.png)

* If you type **no**, the script will exit without executing it.
* If you type **yes**, then you will get prompts to enter the Project ID, bucket location, and Table ID.

11. Type the Project ID, data location, and Table ID.

![](https://files.readme.io/ccb0e8c-image.png)

> 📘 Note:
>
> * Refer to **step 7** to get the **Project ID**.
> * Refer to **step 8** to get the **data location** and **Table ID**.

<br />

![](https://files.readme.io/a6aaed9-image.png)

12. If the BigQuery data transfer service was never used before, then provide the authentication when prompted. The _auth_ prompt will appear and you must click the link to get the verification code.
13. Click **Allow** and then you will get the verification code.

![](https://files.readme.io/a6b8fe3-image.png)

14. Copy the verification code and paste it in the Cloud Shell terminal when you see the prompt for **version_info**.

![](https://files.readme.io/b1bd9d6-image.png)

If it works successfully, you will see that a transfer configuration is created and Terraform starts executing.

![](https://files.readme.io/20b974e-image.png)

Run the Shell script to see the resources created through Terraform.

![](https://files.readme.io/af625f8-image.png)

# Steps to Overcome Failure

If something fails, perform this step before re-running the _Run.sh_ command:

```
Sh delete.sh
```

<Image align="center" border={true} src="https://files.readme.io/5cb2d4a-a2.png" className="border" />

This will fail into the error, which is a dependency error, but you are good to go and can run the _Run.sh_ command again.

<Image align="center" border={true} src="https://files.readme.io/406232a-a3.png" className="border" />

# Generating JSON File for Account Onboarding

A key file, also known as JSON file, can be downloaded from the service account which you created from the onboarding script. After the key file is downloaded, you can use the same file to onboard an account in the platform.

1. Navigate to **IAM & Admin > Service Accounts**.

![](https://files.readme.io/dd819e3-image.png)

2. Click **Service accounts** and then click the service account name created for the platform. In this case, click **corestack-auth**.

![](https://files.readme.io/d376214-image.png)

3. In the **KEYS** tab, click **ADD KEY** list and then select **Create new key**.

![](https://files.readme.io/d1b0940-image.png)

4. In the **Create private key for “corestack-auth”** dialog box, do the following:
   1. In the **Key type field**, click to select **JSON**.
   2. Click **CREATE**.

![](https://files.readme.io/89d9156-image.png)

After the key is downloaded, proceed with GCP account onboarding in the platform.
