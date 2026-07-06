---
title: Azure Onboarding for Assessments
excerpt: >-
  Learn how to onboard your Azure cloud accounts to be compatible with
  Assessments.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: Assessments
---
# Introduction

Once you've finished configuring all the necessary prerequisites in your Azure environment, you're ready to onboard your Azure cloud account(s) into Test Customer 1.

Onboarding in done from within the platform. While the specific onboarding steps may differ slightly depending on which type of cloud account(s) you want to onboard, in general the process is the same for Azure cloud accounts.

In this user guide, we'll walk you through the onboarding steps for different Azure cloud account types and explain what specific actions must be taken in order to properly enable Test Customer 1 Assessments.

> 🚧 Before you start:
>
> If you haven't yet completed the required prerequisite configurations in your Azure cloud environment, please refer to our [Azure Prerequisites for Assessments](doc:azure-prerequisites-for-corestack-assessments) user guide, complete the necessary steps, then return to this user guide.

# Onboard an Azure Subscription (Pay as You Go)

The following steps need to be performed to onboard an **Azure Subscription**.

1. Click **Add New** button in the _Account Governance_ dashboard and select **Single Account**.

<Image align="center" border={true} src="https://files.readme.io/d2192c1-d1.png" className="border" />

2. Click **Start Now**. The onboarding screen appears.

<Image align="center" border={true} src="https://files.readme.io/864446c-d2.png" className="border" />

3. Select **Azure** option in the _Public Cloud_ field.
4. Click **Get Started** button.

<Image align="center" border={true} src="https://files.readme.io/d15cea0-d3.png" className="border" />

5. Under _Access type_, you can select **Assessment** or **Assessment + Governance**. We recommend selecting _Assessment_, since it will allow you to run Test Customer 1 Assessments while only providing the platform with the minimum levels of access. Selecting _Assessment + Governance_ will provide the same experience and functionality as _Assessment_.

> 🚧 Note:
>
> As of **August 2023**, the above statement is true -- however, in future updates, there will be notable differences between the _Assessment_ and _Assessment + Governance_ options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

6. Select the required option in the _Azure Environment_ field. The options are: **Azure Global, Azure China,** and **Azure Government**.
7. Select the required currency in the _Currency_ drop-down list.
8. Click **Next**.

<Image align="center" border={true} src="https://files.readme.io/d398f05-d4.png" className="border" />

9. Provide the details for other fields (_Tenant ID, Application ID, Application Secret_) as explained in the _Pre-onboarding_ section.
10. Click **Validate** button.

<Image align="center" border={true} src="https://files.readme.io/9faac6c-d5.png" className="border" />

11. The **Advanced Settings** section will be displayed with additional fields (_Name, Subscription, Subscription Type, Parent Account,_ and _Scope_).
12. Modify the pre-populated name of the account in the _Name_ field, if required.
13. Select the required subscription in the _Subscription_ drop-down list.
14. Select the **Pay As You Go** option in the _Subscription Type_ field.
15. Select the required option in the _Scope_ field. The options are: **Account, Private,** and **Tenant**.
16. Click **I’m Done** button.

<Image align="center" border={true} src="https://files.readme.io/088ce6a-d6.png" className="border" />

The Azure Subscription will now be onboarded successfully into the platform. Relevant insights and information about the resources available in the account will be populated under each cloud governance pillars in the platform.

# Onboard an Azure CSP Direct Account

The following steps need to be performed to onboard an **Azure CSP Direct account**.

1. Click **Add New** button in the _Account Governance_ dashboard and select **Single Account**.

<Image align="center" border={true} src="https://files.readme.io/070eaac-d1.png" className="border" />

2. Click **Start Now**.

<Image align="center" border={true} src="https://files.readme.io/1f76b1c-d2.png" className="border" />

3. Select **Azure CSP Direct** option in the _Partner Services_ field.
4. Click **Get Started** button.

<Image align="center" border={true} src="https://files.readme.io/419098a-d3.png" className="border" />

5. Under _Access type_, you can select **Assessment** or **Assessment + Governance**. We recommend selecting _Assessment_, since it will allow you to run Test Customer 1 Assessments while only providing the platform with the minimum levels of access. Selecting _Assessment + Governance_ will provide the same experience and functionality as _Assessment_.

> 🚧 Note:
>
> As of **August 2023**, the above statement is true -- however, in future updates there will be notable differences between the _Assessment_ and _Assessment + Governance_ options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

6. Select the required option in the _Azure Environment_ field. The options are: **Azure Global, Azure China,** and **Azure Government**.
7. Select the currency configured in your CSP account from the _Currency_ drop-down list.
8. Click **Next**.

<Image align="center" border={true} src="https://files.readme.io/1f2d5b1-d4.png" className="border" />

9. Provide the details explained (_Tenant ID, Application ID, Application Secret_) in the _Pre-onboarding_ section.

<Image align="center" border={true} src="https://files.readme.io/d3e01d7-d5.png" className="border" />

10. Select the required option in the _Authentication Type_ field. The options are: **App** and **Authorization Code**.
11. Provide additional details (_Redirect URI, Authorization Code_) explained in the _Pre-onboarding_ section, if **Authorization Code** option is selected in the _Authentication Type_ field.
12. Click **Validate** button.
13. If the **App** option is selected in the _Authentication Type_ field, the **Advanced Settings** section will be displayed with additional fields (_Name_ and _Scope_) after you click **Validate** button.
14. Modify the pre-populated name of the account in the _Name_ field, if required.
15. Select the required option in the _Scope_ field. The options are: **Account, Private,** and **Tenant**.
16. Click **I’m Done** button.

<Image align="center" border={true} src="https://files.readme.io/6e25948-d6.png" className="border" />

The Azure CSP Direct account will now be onboarded successfully into the platform. Relevant insights and information about the resources available in the account will be populated under each cloud governance pillars in the platform.

# Onboard an Azure CSP Subscription

The following steps need to be performed to onboard an **Azure CSP Subscription**.

1. Navigate to the **Account Governance Dashboard**.

<Image align="center" border={true} src="https://files.readme.io/cdf0e6a-d2.png" className="border" />

2. Mouse-over the **Azure** tile in the _Cloud Account Summary_ section and click **CSP-Direct**. The list of onboarded Azure CSP Direct accounts appears.

   The associated subscriptions will be displayed as a table. (In the case of Partner to Partner onboardings, a discovered subscription may be associated with another managed service customer, and will require a new tenant to be created. _Select Actions > Create Tenant_, wait 15 minutes, log back in, then continue to next step.)
3. To onboard a subscription, click **Onboard Now** button next to the required subscription in the list.  
   The onboarding screen appears.
4. Under _Access type_, you can select **Assessment** or **Assessment + Governance**. We recommend selecting _Assessment_, since it will allow you to run Test Customer 1 Assessments while only providing the platform with the minimum levels of access. Selecting _Assessment + Governance_ will provide the same experience and functionality as _Assessment_.

> 🚧 Note:
>
> As of **August 2023**, the above statement is true -- however, in future updates, there will be notable differences between the _Assessment_ and _Assessment + Governance_ options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

5. Select the required option in the _Azure Environment_ field. The options are: **Azure Global, Azure China,** and **Azure Government**.
6. The value in the _Currency_ drop-down list will be auto-selected and disabled. It is dependent on the currency configured in your Azure CSP Direct account.
7. Click **Next**.

<Image align="center" border={true} src="https://files.readme.io/9b4aa82-d4.png" className="border" />

8. The value in the _Tenant ID_ field will be auto-populated.
9. Provide the details for other fields (_Application ID, Application Secret_) as explained in the _Pre-onboarding_ section.
10. Click **Validate** button.

<Image align="center" border={true} src="https://files.readme.io/db432a8-d5.png" className="border" />

11. The **Advanced Settings** section will be displayed with additional fields (_Name, Subscription, Subscription Type, Parent Account,_ and _Scope_).
12. Modify the pre-populated name of the account in the _Name_ field, if required.
13. The value in the _Subscription_ field will be auto-populated.
14. The value in the _Subscription Type_ field will be auto-populated.
15. The corresponding Azure CSP Direct account will be auto-selected in the _Parent Account_ field.
16. Select the required option in the _Scope_ field. The options are: **Account, Private,** and **Tenant**.
17. Click **I’m Done** button.

<Image align="center" border={true} src="https://files.readme.io/82e5809-d6.png" className="border" />

The Azure CSP Subscription will be onboarded successfully into the platform. Relevant insights and information about the resources available in the account will be populated under each cloud governance pillars in the platform.

# Onboard an Azure Enrollment (EA) Parent Account

There are two authentication options available to onboard an **Azure EA Parent account** to the platform, with two options to choose from:

1. **Application Method**
2. **API Key Method**

## Onboarding steps for Application Method

The following steps need to be performed to onboard an Azure EA Parent subscription account using the **Application Method:**

1. Login to the platform.

2. Click **ADD NEW > Single Account > Start Now**. The onboarding screen displays.

<Image align="center" border={true} src="https://files.readme.io/25d6779-small-a20.png" className="border" />

3. In the **Enterprise Agreement** field, click to select **Azure EA**.

<Image align="center" border={true} src="https://files.readme.io/aa8e20d-small-a21.png" className="border" />

4. Click **Get Started**.

5. Under _Access type_, you can select **Assessment** or **Assessment + Governance**. We recommend selecting _Assessment_, since it will allow you to run Test Customer 1 Assessments while only providing the platform with the minimum levels of access. Selecting _Assessment + Governance_ will provide the same experience and functionality as _Assessment_.

> 🚧 Note:
>
> As of **August 2023**, the above statement is true -- however, in future updates, there will be notable differences between the _Assessment_ and _Assessment + Governance_ options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

4. In the **Azure Environment** field, click to select one option among **Azure Global, Azure China**, and **Azure Government**.

5. In the **Authentication Protocol** field, click to select **Application**.

6. In the **Currency** list, click to select an appropriate currency.

<Image align="center" border={true} src="https://files.readme.io/c6ede4f-small-a22.png" className="border" />

9. Click **Next**.

10. If the account is going to be onboarded using the application authentication method, type the appropriate details in the **Enrollment ID, Tenant ID, Application ID**, and **Application Secret** boxes. These values can be retrieved as explained in the _Pre-Onboarding_ section.

<Image align="center" border={true} src="https://files.readme.io/9563283-small-a23.png" className="border" />

11. Click **Validate**.

    The **Advanced Settings** section will be displayed with **Name, Subscription, Storage Account,** and **Report Path** fields.

12. Modify the pre-populated name of the account in the **Name** field, if required.

13. In the **Subscription** list, select the required subscription that will be used for onboarding the account in the platform.

14. In the **Storage Account** box, type the storage account name where _**costexport**_ was created.

15. In the **Report Path** field, enter the correct value in the following format:
    ```
    <container name>/<directory path>/<export name>
    ```

<Image align="center" border={true} src="https://files.readme.io/420aaf0-small-a25.png" className="border" />

16. Click **I’m Done**.

The Azure subscription account should now be onboarded successfully in the platform. Any relevant insights and information about the resources available in the account will be populated under each of the cloud governance pillars in the platform.

## Onboarding Steps for API Key Method

The following steps need to be performed to onboard an **Azure EA Parent account** using the **API Key Method:**

1. Access the platform.

2. Click **ADD NEW > Single Account > Start Now**. The onboarding screen displays.

<Image align="center" border={true} src="https://files.readme.io/e475767-small-a16.png" className="border" />

3. In the **Enterprise Agreement** field, select **Azure EA**.

<Image align="center" border={true} src="https://files.readme.io/10a67f6-small-a17.png" className="border" />

4. Click **Get Started**.

5. Under _Access type_, you can select **Assessment** or **Assessment + Governance**. We recommend selecting _Assessment_, since it will allow you to run Test Customer 1 Assessments while only providing the platform with the minimum levels of access. Selecting _Assessment + Governance_ will provide the same experience and functionality as _Assessment_.

> 🚧 Note:
>
> As of **August 2023**, the above statement is true -- however, in future updates, there will be notable differences between the _Assessment_ and _Assessment + Governance_ options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

4. In the **Azure Environment** field, click to select one option among **Azure Global, Azure China,** and **Azure Government**.

5. In the **Authentication Protocol** field, click to select **API Key**.

6. In the **Currency** list, click to select an appropriate currency.

<Image align="center" border={true} src="https://files.readme.io/3aedc98-small-a18.png" className="border" />

9. Click **Next**.

10. If the account is going to be onboarded using the API key method, enter appropriate details in **Enrollment ID** and **API Key** boxes.

<Image align="center" border={true} src="https://files.readme.io/29eea57-small-a19.png" className="border" />

11. Click **Validate**. The **Advanced Settings** section will be displayed.

12. In the **Name** field, modify the pre-populated name of the account, if required.

13. Click **I’m Done**.

    The Azure subscription account is now onboarded successfully in the platform. Relevant insights and information about the resources available in the account will be populated under each cloud governance pillars in the platform.

# Onboard an Azure Enrollment (EA) Subscription

> 📘 Note:
>
> Before onboarding the Azure Enrollment (EA) subscription, it is mandatory to onboard the Azure Enrollment (EA) Parent account in the platform.

The following steps need to be performed to onboard an **Azure Enrollment (EA) Subscription:**

1. Log in to the platform.
2. On the dashboard, click **Add New**, select **Single Account**, and then click **Start Now**. The onboarding screen appears.

<Image align="center" border={true} src="https://files.readme.io/081e84e-small-a20.png" className="border" />

3. In the **Public Cloud** field, select **Azure** and click **Get Started**.

<Image align="center" border={true} src="https://files.readme.io/abd976c-small-a21.png" className="border" />

4. Under _Access type_, you can select **Assessment** or **Assessment + Governance**. We recommend selecting _Assessment_, since it will allow you to run Test Customer 1 Assessments while only providing the platform with the minimum levels of access. Selecting _Assessment + Governance_ will provide the same experience and functionality as _Assessment_.

> 🚧 Note:
>
> As of **August 2023**, the above statement is true -- however, in future updates, there will be notable differences between the _Assessment_ and _Assessment + Governance_ options relating to Test Customer 1 Assessments. This user guide will be updated accordingly at that time.

<Image align="center" border={true} src="https://files.readme.io/5e3ad4a-small-a22.png" className="border" />

5. In the **Azure Environment** field, select the required option. The options are: **Azure Global**, **Azure China**, and **Azure Government**.
6. In the **Currency** drop-down list, click to select the required currency.
7. In the **Environment** drop-down list, click to select the appropriate option. The options are: **Production**, **Staging**, **QA**, and **Development**.
8. Click **Next**.

<Image align="center" border={true} src="https://files.readme.io/3085906-small-a23.png" className="border" />

9. Provide the details for other fields (**Tenant ID, Application ID, Application Secret**) as explained in the _Pre-onboarding_ section.
10. Click **Validate**.

<Image align="center" border={true} src="https://files.readme.io/194bf2e-small-a24.png" className="border" />

The **Advanced Settings** section will be displayed with additional fields ( **Name, Subscription, Subscription Type, Parent Account,**and **Scope**).

11. In the **Name** field, modify the pre-populated name of the account, if required.
12. In the **Subscription** drop-down list, select the required subscription.
13. In the **Subscription Type** field, select the **Enterprise** option.
14. In the **Scope** field, select the required option. The options are: **Account, Private**, and **Tenant**.
15. Click **List Parent Account** and select the parent account.

<Image align="center" border={true} src="https://files.readme.io/27e9934-small-a25.png" className="border" />

16. Click **I’m Done**.

<Image align="center" border={true} src="https://files.readme.io/f8f830f-small-a26.png" className="border" />

The Azure Subscription will now be onboarded successfully into the platform. Relevant insights and information about the resources available in the account will be populated under each cloud governance pillars in the platform.
