---
title: Onboarding Permissions for OCI - Read-Write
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

As part of the OCI account preparation required before onboarding cloud accounts into the platform, you will need to create **least privilege policies** — individual policies that must be attached to your cross-account role that allow the platform to access the OCI data it needs in order to create its reports.

# Least Privilege Policies by Product (Read-Write)

Each least privilege policy provides the necessary permissions to enable core functions in the platform. The policies for enabling **Read-Write** access to the platform are listed below organized by product and platform capability:

<HTMLBlock>{`
<style>
  .content-toc {
    display: none !important;
  }
  .content-body {
    max-width: none !important;
    width: 100% !important;
}
</style>
`}</HTMLBlock>

## FinOps

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Capability
      </th>

      <th>
        Description
      </th>

      <th>
        Least Privilege Permissions
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Cost
        Processing
      </td>

      <td>
        Grants group access to manage usage reports within\
        the tenancy, providing insights into resource consumption\
        and expenditure, and facilitating monitoring, analysis,\
        and reporting for cost optimization purposes.
      </td>

      <td>
        `Allow group <group_name> to manage usage-reports in tenancy`
      </td>
    </tr>

    <tr>
      <td>
        Budget
      </td>

      <td>
        Grants the group the ability to manage usage\
        budgets within the entire tenancy.
      </td>

      <td>
        `Allow group <group_name> to manage usage-budgets in tenancy`
      </td>
    </tr>
  </tbody>
</Table>

## CloudOps

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Capability
      </th>

      <th>
        Description
      </th>

      <th>
        Least Privilege Permissions
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Activity Real Time
        Sync (Write)
      </td>

      <td>
        Grants the group full management\
        access to ONS topics, ONS subscriptions,\
        and service connectors for real-time\
        activity synchronization within\
        the entire tenancy.
      </td>

      <td>
        `Allow group <group_name> to manage ons-topics in tenancy`\
        `Allow group <group_name> to manage ons-subscriptions in tenancy`\
        `Allow group <group_name> to manage serviceconnectors in tenancy`
      </td>
    </tr>

    <tr>
      <td>
        Monitoring Alerts\
        Real Time Sync (Write)
      </td>

      <td>
        Grants the group full management access\
        to alarms, ONS topics, and ONS subscriptions\
        for real-time synchronization of monitoring\
        alerts within the entire tenancy.
      </td>

      <td>
        `Allow group <group_name> to manage alarms in tenancy`\
        `Allow group <group_name> to manage ons-topics in tenancy`\
        `Allow group <group_name> to manage ons-subscriptions in tenancy`
      </td>
    </tr>
  </tbody>
</Table>

## SecOps

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Capability
      </th>

      <th>
        Description
      </th>

      <th>
        Least Privilege Permissions
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Threats Posture
        (Write)
      </td>

      <td>
        Allows the group to manage Cloud Guard\
        family data for threat posture\
        adjustments within the entire tenancy.
      </td>

      <td>
        `Allow group <group_name> to manage cloud-guard-family in tenancy`
      </td>
    </tr>

    <tr>
      <td>
        Vulnerabilities\
        (Write)
      </td>

      <td>
        Enables the group to manage Vulnerability\
        Scanning Service (VSS) family\
        data within the entire tenancy for\
        addressing vulnerabilities.
      </td>

      <td>
        `Allow group <group_name> to manage vss-family in tenancy`
      </td>
    </tr>
  </tbody>
</Table>

## Platform

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Capability
      </th>

      <th>
        Description
      </th>

      <th>
        Least Privilege Permissions
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Tagging
        Governance
      </td>

      <td>
        Grants the group the ability to\
        manage various resources for\
        effective tagging governance\
        within the entire tenancy, including:  

        * Artifact repositories
        * Clusters
        * Database systems
        * Instance pools
        * Load balancers
        * Public IP addresses
        * Repositories
        * Volume backups
        * Volumes
      </td>

      <td>
        `Allow group <group_name> to manage artifact-repositories in tenancy`\
        `Allow group <group_name> to manage clusters in tenancy`\
        `Allow group <group_name> to manage db-systems in tenancy`\
        `Allow group <group_name> to manage instance-pools in tenancy`\
        `Allow group <group_name> to manage load-balancers in tenancy`\
        `Allow group <group_name> to manage public-ips in tenancy`\
        `Allow group <group_name> to manage repos in tenancy`\
        `Allow group <group_name> to manage volume-backups in tenancy`\
        `Allow group <group_name> to manage volumes in tenancy`
      </td>
    </tr>

    <tr>
      <td>
        Inventory\
        Management
      </td>

      <td>
        Grants the group the ability to\
        manage various resources for\
        comprehensive inventory management\
        within the entire tenancy, including:  

        * Artifact repositories
        * Clusters
        * Database systems
        * Instance pools
        * Load balancers
        * Public and private IP addresses
        * Repositories
        * Volume backups
        * Volumes
      </td>

      <td>
        `Allow group <group_name> to manage artifact-repositories in tenancy`\
        `Allow group <group_name> to manage clusters in tenancy`\
        `Allow group <group_name> to manage db-systems in tenancy`\
        `Allow group <group_name> to manage instance-pools in tenancy`\
        `Allow group <group_name> to manage load-balancers in tenancy`\
        `Allow group <group_name> to manage public-ips in tenancy`\
        `Allow group <group_name> to manage repos in tenancy`\
        `Allow group <group_name> to manage volume-backups in tenancy`\
        `Allow group <group_name> to manage volumes in tenancy`\
        `Allow group <group_name> to use private-ips in tenancy`
      </td>
    </tr>

    <tr>
      <td>
        Resource Inventory
      </td>

      <td>
        Grants group access to manage all the\
        resources within the entire tenancy.
      </td>

      <td>
        `Allow group <group_name> to manage all-resources in tenancy`
      </td>
    </tr>
  </tbody>
</Table>
