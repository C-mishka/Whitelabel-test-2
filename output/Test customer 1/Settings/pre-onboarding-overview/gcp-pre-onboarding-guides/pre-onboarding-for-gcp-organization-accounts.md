---
title: Pre-Onboarding for GCP Organization Accounts
excerpt: ''
deprecated: false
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
# Introduction

1. You need the Organization ID which can be found in the hierarchy. After you get the Organization ID, paste the details in a notepad and use this information when prompted.

2. You will also need the service account email later, when prompted. Perform the following steps to retrieve them:\
   a. Navigate to the billing project\
   b. Under IAM, you will find the service account that you have created to onboard the billing project into Corestack.

Paste the service account email in a notepad so you can access this information when prompted.

3. On the Cloud Shell Terminal screen, switch directory, using the command provided below:\
   cd Onboarding\_Templates/GCP/Assesment+gov-module-org/core

4. On the Cloud Shell Editor screen, run the command:\
   sh run.sh\
   A message is displayed asking if you have the Organization level Security Admin Role and the Service Usage Admin needed to successfully run the script.

5. In the command prompt, type yes or no.

If you type no, the script will exit without executing it.\
If you type yes, then you will get prompts to enter the Organization ID and service account email.

6. Type the Organization ID and service account email.

A message is displayed asking if you have Assign predefined role to successfully run the script.

7. In the command prompt, type yes.

8. Once the script execution is successful, run the below commands:\
   cd ..\
   cd GCP\_Proj\_Org\_API\_Enabler/\
   sh run.sh

you will get prompts to enter the Organization ID

After the script execution is successful, proceed with GCP account onboarding in the platform.
