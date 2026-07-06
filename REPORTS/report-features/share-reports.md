---
title: Share Reports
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
  uri: REPORTS
---
# Introduction

Test Customer 1 users can share analytics reports with any other internal users or customers within Test Customer 1. 

It's not necessary for internal users/customers to have Test Customer 1 credentials to access those reports. A Test Customer 1 user (who is going to share the report) needs to know the internal user/customer email ID to share the report with them. 

After the report is shared with the internal user/customer, a link is sent to their email address. The internal user/customer can then use a one-time password (OTP) sent to their email to authenticate their email ID. 

After the authentication is complete, the internal user/customer can access the report without using any other credentials. 

# How to Share Reports

Perform the following steps to share a report: 

1. Open the Test Customer 1 application. 
2. On the left vertical pane, click **Reports** and navigate to any of the analytics reports for a particular tenant. 
3. Click **Share Report**.

<Image align="center" className="border" border={true} src="https://files.readme.io/0b13b05-a1.png" />

The **Share Report** dialog box appears. 

4. In the **Share Report** dialog box, enter the following details to share the report: 
   * In the **Tenants** list, click to select one or more tenants with whom the report needs to be shared, then click **Apply**. 
   * In the **Cloud Account** list, click to select the cloud account(s), and then click **Apply**. 
   * In the **Add Email Address** text box, type the email ID of the recipient(s). Multiple email IDs can be added and the report can be shared with multiple users at a time. 
5. Click **Share**.

   <Image align="center" className="border" border={true} src="https://files.readme.io/4635e35-a2.png" />

<br />

6. The recipient must open the email sent from Test Customer 1 and click the link to access the report. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/54dc4fa-small-a3.png" />

A  **SIGN IN**dialog box displays and it needs to be filled. 

7. In the **Email** box, the recipient must type their email ID and then click **SEND OTP**. 

   <Image align="center" className="border" border={true} src="https://files.readme.io/0b65d99-small-a4.png" />
8. After the one-time password (OTP) is sent to their email, the recipient must type in the OTP. The OTP authenticates the email ID of the recipient, and they can then access the report sent from Test Customer 1. 

> 📘 Tip:
>
> * If the recipient of the report link forwards that report link to another person (who is not included as recipient), then that other person will not be able to open the report with their email. The other person will not receive the OTP as well. 
> * Only a valid recipient with whom the report link is shared can open the report by entering their email ID and OTP sent to their email address.
