---
title: Test Customer 1 External APIs
excerpt: Learn the basics of Test Customer 1's APIs and how you can get started using them.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: API Guide
---
# Overview

Test Customer 1 offers a wide range of REST APIs to integrate with your product or external services/tools programmatically. With REST API support it's possible to integrate with almost all of the programming languages, while the integration varies from one language to the other.

Test Customer 1's API guide not only provides information about the REST APIs available in cURL format but also provides the code snippets for widely-used programming languages, such as Java, Python, JavaScript, PHP, and so on.

Before drilling into our [API reference](https://docs.corestack.io/reference), it's important to understand some key fundamentals.

# Test Customer 1 Organization – Tenant Structure

Test Customer 1 out of the box supports multi-tenancy. In enterprises and IT organizations, there are bound to be multiple departments. Associates and resources under each department often need to be isolated from each other. This isolation is not only needed for financial accounting but also for security and management purposes. Associates can have access to multiple departments, but their permission levels will likely vary between departments.

In an **enterprise**, some common departments include Operations, Finance, and R&D -- these can also be considered as tenants in Test Customer 1.

The below diagram shows a sample mapping for a similar setup:

<Image align="center" alt={1006} caption="Model 1: Mapping Enterprise and Test Customer 1 Structure" title="hier-model-1.png" src="https://files.readme.io/07e3a02-hier-model-1.png" />

In an **IT organization**, some common teams include QA, Engineering, and DevOps -- these can also be considered as tenants in Test Customer 1.

The below diagram shows a sample mapping for a similar setup:

<Image align="center" alt={1006} caption="Model 2: Mapping IT Organization and Test Customer 1 Structure" title="hier-model-2.png" src="https://files.readme.io/40edec0-hier-model-2.png" />

For more detailed information about Accounts, Tenants, Users, and Roles, please refer to our other user guides.

# Test Customer 1 API Modules

The Test Customer 1 API is organized around the following modules. Please note that this is very similar to the Test Customer 1 cloud governance pillars around OSCAR, compliance, and self-service.

| S.No. | Module Name        | Module Description                                                                                                                                                                                                                                                                                                                  |
| :---- | :----------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Authorization      | These APIs provide a secure authorization mechanism to access the Test Customer 1 APIs.                                                                                                                                                                                                                                                   |
| 2     | Identity           | These APIs will provide you with the ability to manage Test Customer 1 account-related identity and access information such as tenants, users, roles and permissions, passwords, etc.                                                                                                                                                     |
| 3     | Guardrails         | These APIs will help you to create, manage, and execute the guardrail policies using Test Customer 1 on your cloud accounts. The policies can be used to assess, audit, and evaluate the configurations of your cloud resources so that those resources stay compliant with your corporate standards and service level agreements (SLAs). |
| 4     | Account Governance | These APIs allow you to manage and set up assessments of your cloud accounts against Test Customer 1 cloud governance pillars.                                                                                                                                                                                                            |
| 5     | Operations         | These APIs will provide you with the ability to operate and manage your cloud resources efficiently using various features such as automation, monitoring, notifications, and activity tracking.                                                                                                                                    |
| 6     | Security           | These APIs will provide you with the ability to manage the security governance of your cloud accounts as well as identify security vulnerabilities and threats, and resolve them.                                                                                                                                                   |
| 7     | Cost               | These APIs will provide you with the ability to create a customized controlling mechanism that can control your cloud expenses within budgets and reduce cloud waste by continually discovering and eliminating inefficient resources.                                                                                              |
| 8     | Access             | These APIs will provide you with the ability to configure secure access of resources in your cloud environment and protect users’ data and assets from unauthorized access.                                                                                                                                                         |
| 9     | Resource           | These APIs will provide you with the ability to define, enforce, and track the resource naming and tagging standards, sizing, and their usage by regions. It also enables you to follow consistent and standard practices pertaining to resource deployment, management, and reporting.                                             |
| 10    | Compliance         | These APIs will provide you with the ability to assess your cloud environment for its compliance status against standards and regulations that are relevant to your organization – ISO, NIST, HIPAA, PCI, CIS, FedRAMP, AWS Well-Architected framework, and custom standards.                                                       |
| 11    | Self Service       | These APIs will provide you with the ability to configure a simplified self-service cloud consumption model for end users that is tied to approval workflows. It enables you to automate repetitive tasks and focus on key deliverables.                                                                                            |

# Authentication and Authorization

## Introduction

To access the Test Customer 1 API, you will need an **auth token** and **username**.

The auth token is a short-lived token that provides authorization to perform API operations. An auth token can be generated using the Authorization API by providing the Access Key and Secret Key.

The **Access Key** and **Secret Key** are the access credentials you would need to generate the authorization token. The AuthToken API is used to generate an Auth Token by providing these access credentials.

Once the user is terminated or suspended in Test Customer 1, the associated user's "Access Key" and "Secret Key" will no longer be working. If the user authentication is enabled using SSO, the user will be created in the platform but the authentication will be done using the user organization LDAP. Once the user is terminated or suspended in the organization LDAP, the user can no longer authenticate to access the platform. In this case, the respective user's "Access Key" needs to be deleted in the platform.

All other Test Customer 1 API calls require a **Username** and **Auth-token**.  A few API calls, in addition, may require **TenantID and/or Account ID** as well. All these values are available in the authorization API response.

A Test Customer 1 account can have multiple tenants, which is why providing a tenant ID is mandatory in order to perform API operations under the corresponding tenant.

_Refer to the API guide for the detailed information about r[AuthToken (Authentication) API](ref:authtoken)._

![](https://files.readme.io/26c7564-Picture3.png "Picture3.png")

## Authentication Headers

The following authentication headers must be available as part of all API requests:

| Header       | Value                                    |
| :----------- | :--------------------------------------- |
| Content-Type | application/json                         |
| X-Auth-User  | Username of the tenant                   |
| X-Auth-Token | Token generated as part of AuthToken API |

> 📘 Note:
>
> **X-Auth-User** and **X-Auth-Token** are required for all API operations -- except the Authentication API.

### Sample API Request with Authentication Headers

The following example demonstrates how to use authentication headers and retrieve the list of all tenants within a Test Customer 1 Account.

```curl cURL Reference
curl -X GET -H “X-Auth-Token: [[Access Token]]” -H “X-Auth-User: [[username]]” https://api-discover.corestack.io/v1/tenants
```
```curl Sample Request
curl -X GET -H “X-Auth-Token: abcedefghijklmno34567890” -H “X-Auth-User: cs_user” https://api-discover.corestack.io/v1/tenants
```

## How to get the Access Key and Secret Key

In order to access Test Customer 1 APIs, a user must have an Access Key and Secret Key.

Follow the steps provided below to generate an Access Key and Secret Key:

1. Login to Test Customer 1 as _ops_admin_.
2. Navigate to the **Users** Page:  
   a. Click the _settings_ icon in the top-right.  
   b. Click **Users** from the menu.  
   c. The Users page will be displayed along with the list of users available under the Test Customer 1 Account.
3. Click **‘+‘ icon** to add a new user.
4. Fill in the necessary details and provide a valid email address.
5. The role and tenant access determines the access control for the user and the APIs they can access.
6. Select the checkbox “**Generate API Access**” in the bottom-right.
7. Click **Create User**.
8. The user will receive an activation email to create a password for the newly created user account.

Once it is activated, the user account will be successfully created. The user also receives an email with the _API URL_, _Access Key_, and _Secret Key_.

![](https://files.readme.io/8b621e7-Picture4.png "Picture4.png")

## Regenerate Access/Secret Keys

Perform the following steps to regenerate the Access Key and/or Secret Key:

1. Login to Test Customer 1 as the user that has the privilege to manage users (_e.g., ops_admin_).
2. Navigate to **Users** Page:  
   a. Click the _settings_ icon in the top-right.  
   b. Click **Users** from the menu.  
   c. The _Users_ page will be displayed along with the list of users available under the Test Customer 1 Account.
3. Select the user for whom the API keys need to be regenerated.
4. Expand the section **API Access** in the right pane.
5. This section will have the _Access Key_ and _Valid Till_ information along with a “_REGENERATE KEY_” button.
6. Clicking on the “**REGENERATE KEY**” button will overwrite the existing key and create a new key. The old keys will become invalid after regenerating.
7. The user will receive an email with the regenerated _Access Key_ and _Secret Key_.

![](https://files.readme.io/1c9da61-Picture5.png "Picture5.png")

## How to Retrieve the Authorization Token

Once you have the access credentials, you can create an authorization token using the Authorization API.

The following code demonstrates how to retrieve authorization token using AuthToken API.

Use the following AuthToken API to generate an authorization token:

```curl cURL Reference
curl -X POST -d  {"access_key":"[[AccessKey}}", "secret_key":"SecretKey"} -H "Content-Type: application/json" https://api-discover.corestack.io/v1/auth/tokens
```
```curl Sample Request
curl -X POST -d  {"access_key":"a1b2c3d4e5f6g7h8i9j", "secret_key":"abcdefghijk1234567890"} -H "Content-Type: application/json" https://api-discover.corestack.io/v1/auth/tokens
```

## How to Use the Authorization Token

The following example demonstrates how to use the authentication token generated using the AuthToken API and access Test Customer 1's external APIs.

Construct an API request similar to the one explained below for requesting API operation. The following example explains how to retrieve the list of all tenants within a Test Customer 1 Account:

```curl cURL Reference
curl -X GET -H “X-Auth-Token: [[Access Token]]” -H “X-Auth-User: [[username]]” https://api-discover.corestack.io/v1/tenants
```
```curl Sample Request
curl -X GET -H “X-Auth-Token: abcedefghijklmno34567890” -H “X-Auth-User: cs_user” https://api-discover.corestack.io/v1/tenants
```

> 📘 Note:
>
> All the Test Customer 1 APIs can be tried virtually in the Developer Portal.

## HTTP Verbs

The following table contains the **REST API HTTP Verbs** supported by Test Customer 1.

| Verb   | Operation                                                                                                                                |
| :----- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| GET    | To lList all resources or Get a specific resource. Request Body is not supported.                                                        |
| PUT    | To Update properties of existing resources. Also used to perform specific actions on an existing resource.                               |
| POST   | To Create new resource and in some cases used for fetching resources with complex parameters which cannot be accommodated in GET method. |
| DELETE | To Delete one or more existing resources.                                                                                                |

## Response Codes

The following table provides a list of response codes that can be expected in response to an API request, and describes the result of an API operation.

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Response Code
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        200 – Ok
      </td>

      <td>
        The operation was successful, and a response has been returned (GET and PUT requests).
      </td>
    </tr>

    <tr>
      <td>
        201 – Created
      </td>

      <td>
        The operation was successful, the posted entity has been created and requested information is returned in the response-body (POST request).
      </td>
    </tr>

    <tr>
      <td>
        204 – No Content
      </td>

      <td>
        The operation was successful, the requested entity has been deleted and therefore there is no response-body returned (DELETE request).
      </td>
    </tr>

    <tr>
      <td>
        401 – Unauthorized
      </td>

      <td>
        The operation failed. The operation requires Authentication headers to be set. If this was present in the request, there are chances that supplied credentials are not valid or the user is not authorized to perform this operation.  
        X-Auth-User & X-Auth-Token headers should have valid credentials.
      </td>
    </tr>

    <tr>
      <td>
        403 – Forbidden
      </td>

      <td>
        The operation is forbidden and should not be re-attempted. This does not imply an issue with authentication, it’s an operation that is not allowed.

        * Example:_ deleting a task that is part of a running process is not allowed and will never be allowed, regardless of the user or process/task state.
      </td>
    </tr>

    <tr>
      <td>
        404 – Not Found
      </td>

      <td>
        The operation failed. The requested resource was not found.
      </td>
    </tr>

    <tr>
      <td>
        405 – Method Not Allowed
      </td>

      <td>
        The operation failed. The HTTP method used is not allowed for this resource.

        * Example:_ trying to update (PUT) a deployment-resource will result in a 405 status.
      </td>
    </tr>

    <tr>
      <td>
        409 – Conflict
      </td>

      <td>
        The operation failed. The operation causes an update of a resource that has been updated by another operation, which makes the update no longer valid. Can also indicate a resource that is being created in a collection where a resource with that identifier already exists.
      </td>
    </tr>

    <tr>
      <td>
        500 – Internal Server Error
      </td>

      <td>
        The operation failed. An unexpected exception occurred while executing the operation. The response-body contains needed details about the error.
      </td>
    </tr>
  </tbody>
</Table>

## Supported Data Types – URL Query Parameters

Test Customer 1 supports widely used data types as part of the URL query parameters, as shown in the table below:

| Type    | Format                                                                                                                                                                                            |
| :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| String  | Plain text parameters. Can contain special characters, numerals and alphabets with proper URL encoding.                                                                                           |
| Integer | Parameter representing an integer value. Can only contain numeric non-decimal values, between -2.147.483.648 and 2.147.483.647                                                                    |
| Long    | Parameter representing a long value. Can only contain numeric non-decimal values, between -9.223.372.036.854.775.808 and 9.223.372.036.854.775.807                                                |
| Boolean | Parameter representing a Boolean value. Can be either true or false. Any other values other than these two, will be considered as a string input throwing 405 – Bad request response.             |
| Date    | Parameter representing a date value. Use the ISO-8601 date-format (see [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601) on Wikipedia) with both time and date values (e.g., 2013-04-03T23:45Z). |

## Supported Data Types – Request/Response JSON Data Types

Test Customer 1 supports widely used data types as part of the request/response body, as shown in the table below:

| Type    | Format                                                                                                                                                                                                                       |
| :------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| String  | Plain text parameters.                                                                                                                                                                                                       |
| Integer | Parameter representing an integer value. Can only contain numeric non-decimal values, between -2.147.483.648 and 2.147.483.647                                                                                               |
| Long    | Parameter representing a long value. Can only contain numeric non-decimal values, between -9.223.372.036.854.775.808 and 9.223.372.036.854.775.807                                                                           |
| Boolean | Parameter representing a Boolean value. Can be either true or false. Any other values other than these two, will be considered as a string input throwing 405 – Bad request response.                                        |
| Date    | Parameter representing a date value, using a JSON text. Use the ISO-8601 date-format (see [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601) on Wikipedia) using both time and date-components (e.g., “2013-04- 03T23:45Z”). |

 

## Other Information

### Pagination

Pagination applies to only **LIST** actions such as _ListTenants, ListUsers_ and so on.

### Query Parameter Usage

_'Limit'_ in query parameter is used to limit the number of records in the response, whereas _'page'_ in query parameter is used to provide the page number.

```html Sample URL
http://<list_api_endpoint>?limit=25&page=2
```

### Actions not supported through API

The following actions are not supported by Test Customer 1 through APIs.

* CloudAccount API actions for Azure

> 📘 Note:
>
> To view the list of APIs, [click here](https://corestackdocs.readme.io/reference).
