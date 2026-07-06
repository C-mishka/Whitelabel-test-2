---
title: Set Up an Organizational Hierarchy
excerpt: >-
  Understand what options you have for setting up your organization structure in
  the platform.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: endpoint
      slug: account-governance
      title: Account Governance
    - type: basic
      slug: tenant-admin
      title: Tenant Admin
    - type: basic
      slug: users
      title: Users
    - type: basic
      slug: role-based-access
      title: Role-Based Access Control (RBAC)
category:
  uri: Getting Started
---
# Overview

Once you have completed the initial steps for setting up your account, you can organize your tenants and users into a hierarchy. This will help you facilitate efficient, role-based activities inside your account and help drive better accountability across your team(s).

In this user guide, we'll briefly explain how organizational hierarchy works within the platform as well as what options you have for setting that up.

# Tenant Organization

The platform supports **multi-tenancy** by default. 

In enterprises and IT organizations, there will be multiple departments. Associates and resources under each department are normally isolated from each other. This isolation is needed not only for financial accounting but also for security and management. Though the associates can have access to multiple departments, their permissions will vary.

## Tenant Structure for Enterprises

In an **enterprise**, there can be multiple departments such as Operations, Finance, and R\&D. These can be considered as **tenants** in the platform. The diagram below shows a sample mapping for a similar setup:

<Image title="hier-model-1.png" alt={1006} align="center" src="https://files.readme.io/d53e9abf7ce10fd7719a2ab7708894ec5b0efad5ddb7c28008ec93ac5e386367-org-1.PNG">
  Model 1: Mapping Enterprise and Platform Structure
</Image>

## Tenant Structure for IT Organizations

In an **IT organization**, there can be multiple teams such as QA, Engineering, and DevOps. These can be considered as tenants in the platform. The diagram below shows a sample mapping for a similar setup:

<Image title="hier-model-2.png" alt={1006} align="center" src="https://files.readme.io/94a78db596fd9f15a03d6f36661dbd33749142c7a64840576d206eeca662b16f-org-2.PNG">
  Model 2: Mapping IT Organization and Platform Structure
</Image>

## Tenant Structure for MSP Organizations

**MSP organizations** typically manage multiple customers and their cloud resources across different platforms. These can be connected back to tenants in the platform. The diagram below shows a sample mapping for a similar setup:

<Image title="hier-model-3.png" alt={1303} align="center" src="https://files.readme.io/a72e82ff0fdd7a7d8b9fc13f4f8ea4f3834b54760152838752fc3d43cb4c972a-org-3.PNG">
  Model 3: Mapping MSP and Platform Structure
</Image>

It's up to you how you set up your organizational hierarchy within the platform, but hopefully these samples provide some good inspiration based on real use cases.

Please refer to the user guide pages for [Account Management](doc:account-management), [Tenant Management](doc:tenant-admin), and [Identity and Access Management](doc:identity-and-access-management) for more detailed information.
