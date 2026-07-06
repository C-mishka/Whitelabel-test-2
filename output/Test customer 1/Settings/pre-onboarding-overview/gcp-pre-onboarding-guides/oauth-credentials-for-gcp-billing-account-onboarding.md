---
title: OAuth Credentials for GCP Billing Account Onboarding
deprecated: false
hidden: false
metadata:
  robots: index
category:
  uri: Settings
---
# Introduction

This user guide explains about how to grant access, assign roles, and configure the OAuth consent screen to enable secure authentication for creating OAuth credentials for onboarding GCP billing accounts.

# Create OAuth Credentials

Perform the following steps to create OAuth credentials:

1. Go to console.cloud.google.com.
2. To begin assigning permissions for OAuth creation, click **Grant access**.

   <Image align="center" border={true} src="https://files.readme.io/d4d8ae76e1476d8607ac7f2983475f0743707a561277e7cf718e7c484577924d-Picture1.png" className="border" />
3. To add new users or service accounts for access, click **New principals**.

   <Image align="center" border={true} src="https://files.readme.io/de90d4425c9adf9ed5128ae0d293912f23f648723782679a9759e9e967dde7c7-Picture2.png" className="border" />
4. In the **New principals** box, enter your email address to specify the principal who will receive access.

   <Image align="center" border={true} src="https://files.readme.io/a34ce4e4cd8b56806266ec414bba2276a9d20c1afc68dbc5fb33be9b6c0a2034-Picture3.png" className="border" />
5. To confirm the principal's identity, select the user from the suggested list.

   <Image align="center" border={true} src="https://files.readme.io/4712daca9f800e5741446c26ae4793fa53d2ac9998c4107bf41d6a8d71df3ae2-Picture4.png" className="border" />
6. For assigning permissions, click the **Select a role** drop-down. You can enter the role name to filter and find the appropriate permissions to assign.

   <Image align="center" border={true} src="https://files.readme.io/5fb4f1e54ad607959bf55915ebae25cc565115a9c1134d2457dfe6e32bbc78af-Picture5.png" className="border" />
7. To grant full access to most of the Google Cloud resources, click to select the **Owner** role.

   <Image align="center" border={true} src="https://files.readme.io/e8d39c22db5b603d19c72214a9767ce825332565e8c093b5313f88ee56fc2657-Picture7.png" className="border" />
8. To assign multiple permissions to the principal, click **Add another role**.

   <Image align="center" border={true} src="https://files.readme.io/0d03e6690c314a0597304cc34c37296f530e9e0fb24d79c174f79fc5cf6a7afa-Picture8.png" className="border" />
9. For selecting an additional role, click the **Select a role** drop-down list.

   <Image align="center" border={true} src="https://files.readme.io/fbf449b96e6a7ac670f279f90fbea43fa2f9e3aabd14197062495748b10e5312-Picture9.png" className="border" />
10. Enter "**big**" to filter roles and locate the **BigQuery Admin** role.
11. To grant administrative access to BigQuery resources, choose the **BigQuery Admin** role.

    <Image align="center" border={true} src="https://files.readme.io/70c6f671a4cdc93dc7927e8c354013c620364e879d8110d5843b8b5b1f88a6d5-Picture10.png" className="border" />
12. To apply the assigned roles and complete the IAM access submission process, click **Save**

# Enable Secure Authentication

Perform the following steps to configure the necessary client settings to enable secure authentication:

1. To begin navigating the GCP console, click the "**Search for resources, docs, products, and more**" search box.

   <Image align="center" border={true} src="https://files.readme.io/b5f64048fa47988302e7a80f153cbc25a1c8eac7a4af53538649a4753a7449ae-Picture11.png" className="border" />
2. To access the area where you manage authentication credentials for your GCP projects, click **Credentials**.

   <Image align="center" border={true} src="https://files.readme.io/bddbf2053d0f947c7fb6851a92b539a2c805a437985246c0606ef64ec0223330-Picture12.png" className="border" />
3. To start the process of creating new credentials within the GCP console, click the **hamburger menu** icon.

   <Image align="center" border={true} src="https://files.readme.io/1be74b0a6ad8b5e013d61a961b2ac3c611d8fce496797aec78f4dc4a96d3a82d-Picture13.png" className="border" />
4. To configure the consent details that users will see during authentication, click **OAuth consent screen**.

   <Image align="center" border={true} src="https://files.readme.io/c1744b57cdc1d043e7b01db0a2c4c21c3aa873393123ad5885fab1562109ea0e-Picture14.png" className="border" />
5. To view and manage OAuth client IDs associated with your project, click **Clients**.

   <Image align="center" border={false} src="https://files.readme.io/3ab7986d9e210567f1ea30e6b9a5f6254918a3ac919ee671f5517d84d4f88974-Picture15.png" />
6. To begin setting up a new OAuth client for your application, click **Create client**.

   <Image align="center" border={true} src="https://files.readme.io/c96c9663ec0478c2b5f3920bf0df77067fe3b295eae80b47fdf46b072aeafe4a-Picture16.png" className="border" />
7. In the **Application type** drop-down list, click to select the type of OAuth client you want to create.

   <Image align="center" border={true} src="https://files.readme.io/6c0e96501c1671699f0c639d0c37ef7d8b049eeb51be9fddef5b27bf5bd4c75f-Picture17.png" className="border" />

   In this case, select **Web application** to specify that the OAuth client will be used by a web-based app.

   <Image align="center" border={false} src="https://files.readme.io/9f4f5520d1fe93314c6da8b5eb725b75679b46ead3bcce2435f682693216ebb2-Picture18.png" />
8. In the **Name** box, enter a descriptive identifier for your OAuth client. In this case, enter your client's name as **GCP_onboarding** to clearly label this credential for billing account onboarding.

   <Image align="center" border={true} src="https://files.readme.io/a2a58a164b33be0727d1812aea89a8c89ee665167817005207458a1369138d83-Picture20.png" className="border" />
9. To specify authorized redirect URIs for your OAuth client, click **Add URI**.

   <Image align="center" border={true} src="https://files.readme.io/15cf4f71e76bfa1f1e97a69c236de129185f583e8ad45ec5b867dfd3898b6998-Picture21.png" className="border" />
10. To input the first authorized redirect URI, click **URIs 1** and enter the first redirect URI as "[https://onboard](https://onboard)" to define where authentication responses are sent.

    <Image align="center" border={true} src="https://files.readme.io/871915df0f19474239b5559a0d2f1906fbdce1a4fdbb95e98842e197c03f1474-Picture22.png" className="border" />
11. Click **Add URI** and enter the second redirect URI as "[https://onboard.corestack](https://onboard.corestack)" to include the additional authorized endpoints.

    <Image align="center" border={true} src="https://files.readme.io/4e44acf95a05f64225d7ea94d891ae173f1bb711fa626d929b40040983995760-Picture23.png" className="border" />
12. To manage your redirect URIs, click **Authorized redirect URIs -- For use with requests from a web server**.

    <Image align="center" border={true} src="https://files.readme.io/3bea46fb5b65818f6f39e04f41d53f8a46347bb432836ab564290929c9e5109e-Picture24.png" className="border" />
13. To add more authorized redirect URIs for your OAuth client, click **Add URI**.

    <Image align="center" border={true} src="https://files.readme.io/355c847074a25331bf8b11f5607b5b46015a9f6594a1dce3fd6ad7bbb945a88c-Picture26.png" className="border" />
14. To specify an additional authorized endpoint, enter the fourth redirect URI as "[https://www](https://www)".
15. Click **Add URI** and enter the fifth redirect URI as "[https://www.corestack](https://www.corestack)" to expand your authorized URI list.
16. To generate the OAuth client with the specified settings and redirect URIs, click **Create**.
17. To save the OAuth client credentials file needed for authentication integration, click **Download JSON**.

    <Image align="center" border={true} src="https://files.readme.io/416e6765ffb319843c0e9f6378c0fc2cd119b0af02d17668d3eef9b9f4a1f311-Picture27.png" className="border" />
18. Click **OK** to confirm the creation process and close the dialog box.

    <Image align="center" border={false} src="https://files.readme.io/77cb1b67a01e2758d116656cdcf7b098408bbb950b6e9e2abc026e6a3c8a5d1a-Picture28.png" />

You have successfully created OAuth credentials for GCP billing account onboarding by configuring client details and authorized redirect URIs. Next, use the downloaded JSON file to integrate authentication into your application securely.

<br />
