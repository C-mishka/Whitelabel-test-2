---
title: Release Notes 3.6
excerpt: 'Release Date: 9 April, 2022'
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: Release Notes
---
# FinOps

## Cost Posture

* In **Cost** > **Posture**:\
   \-- Only onboarded cloud providers appear in the summary widget.\
  \-- Total cost shows cost data for each cloud account.\
  \-- You can save custom page level view and set as a default view.\
  \-- The cloud account cost data includes month wise filter, instead of relative text like previous month, last 3 months, etc. 

* In **Cost** > **Posture**> **Visibility**:\
  \-- For multiple month selections, individual month-level cost along with total cost appears.\
  \-- In line charts, data points will not be marked for data not available for a specific day or month.\
  \-- Legends appear for line charts.

## Cost Recommendations

* In **Recommendation** > **Category** > **Cost**:\
  \-- Added recommendations with respect to cost governance policies.

## Cost Optimizer

* In **Cost** > **Cost Optimizer**:\
  \-- Consolidated Test Customer 1 recommender and cloud native recommendations.

## Cost Optimization

* For Azure account, added Test Customer 1 rule based cost saving policies.\
  \-- AZURE\_MARIADB\_DATABASE\_SERVERS\_ORPHANED\
  \-- AZURE\_MYSQL\_DATABASE\_SERVERS\_ORPHANED\
  \-- AZURE\_PGSQL\_DATABASE\_SERVERS\_ORPHANED\
  \-- AZURE\_SQL\_SERVER\_DATABASE\_SERVERS\_IDLE\
  \-- AZURE\_SQL\_SERVER\_DATABASE\_SERVERS\_ORPHANED\
  \-- Azure\_PGSQL\_Database\_Servers\_Idle\
  \-- Azure\_MySQL\_Database\_Servers\_Idle

* For GCP account, added Test Customer 1 rule based cost saving policies.\
  \-- GCP\_SQL\_SERVER\_DATABASE\_SERVERS\_ORPHANED\
  \-- GCP\_MYSQL\_DATABASE\_SERVERS\_ORPHANED\
  \-- GCP\_PGSQL\_DATABASE\_SERVERS\_ORPHANED

# SecOps​​​​​​​​​​​​​​

## Compliance Posture

* In **Compliance** > **Posture**:\
  \-- Grouped standards view against cloud accounts  with respect to cloud providers. Resource view grouped under policies for quick remediation.
* In **Compliance** > **Posture** > **Visibility**:\
  \-- Added insights into control and resource success and violation.
* In **Compliance** > **Posture** > **Visibility** > \{Policy Name}:\
  \-- Quick remediation to improve compliance posture.

## OneLogin SSO Integration

* Account administrator can enable/disable OneLogin Single Sign-On (SSO) multi factor authentication (MFA) at account level.

## Role-Based Access Control (RBAC)

* New role as Tenant\_admin to create and inherit permissions from Account\_admin.
* As an Account/Tenant admin you have an option to create a user group and assign relevant role to the group. Admin can add/remove users from the group.

## Compliance Assessment

* Added OCI standard to compliance assessment report.

## Enterprise Cloud Compliance (ECC)

* Upgraded AC3 controls to NIST v5 

# CloudOps​​​​​​​

## VMware Onboarding

Test Customer 1 allows you to onboard a VMware account. It supports below resources.

* Network Network Networks
* Network Network IP-Ranges
* Network Network Load-Balancer
* Network Network Domains
* Network Network Network-Profiles
* Network Network Security-Groups
* Storage Storage Storages
* Compute Compute Virtual Machine 

## OCI Onboarding

* Added OCI Activity Post Onboarding configuration. The resource activities are stored and show in operations posture.

* Added OCI Alerts and Activity Post Onboarding configuration. The resource activities are stored and shown in operations posture.

## GCP Metrics

Added GCP Metrics 

### Redis

* clients/blocked
* clients/connected
* commands/calls
* commands/total\_time
* commands/usec\_per\_call
* keyspace/avg\_ttl
* keyspace/keys
* keyspace/keys\_with\_expiration
* persistence/rdb/bgsave\_in\_progress
* replication/master/slaves/lag
* stats/memory/maxmemory
* stats/memory/system\_memory\_usage\_ratio
* stats/memory/usage
* stats/memory/usage\_ratio

### Load\_Balancing

* https/backend\_latencies
* https/backend\_request\_bytes\_count
* https/backend\_request\_count
* https/backend\_response\_bytes\_count
* https/frontend\_tcp\_rtt
* https/internal/backend\_latencies
* https/internal/request\_bytes\_count
* https/internal/request\_count
* https/internal/response\_bytes\_count
* https/internal/total\_latencies
* https/request\_bytes\_count

### Cloud\_Filestore

* nfs/server/average\_read\_latency
* nfs/server/average\_write\_latency
* nfs/server/free\_bytes

## Reports

* OCI Cost Daily - This report tracks the oracle cloud account daily cost for current month and last month. The dimensions include: cloud account, product category and region.

* OCI Cost Monthly - This report tracks the oracle cloud account monthly cost for last 12 months. The dimensions include: cloud account, product category, region and tags.

* OCI Consolidated Charge Report - A paginated report which provides the consolidated cost for last 3 months at resource level.

* AWS Linked Account Cost Report - The executive level can view this report for the spent pattern over quarters, months and so on. It is consolidated view of all cloud services for AWS linked accounts.

* Workspace Analytics - This report tracks the workspace resources related activities, such as cost growth and usage growth. It also provides a view around workspace mode.

* All the reports now includes white labelled logo.

* Added below fields to EC2 instance page.\
  \-- Instance growth\
  \-- Top 10 instance types\
  \-- Server instance cost growth\
  \-- Top 10 Instances based on CPU Consumption\
  \-- Tag & Resource name

* In GCP monthly report, the folder id is stored in the resource wise billing daily and monthly collections and is displayed in the GCP monthly cost reports.

## White Labeling

* White-labeled notification emails. Organization name received as input is used in place of Corestack in the email content.

# Bug Fixes

* User sessions log out frequently for the Mac users using the Edge browser.
* Access Token is not generated in API production Wrapper.
* Error occurs in policy execution when concurrent compliance standards are executed. 
* Test Customer 1 recommended guardrails do not execute post account onboarding. 
* Test Customer 1 portal do not load in latest Chrome browser.
* Operational alerts and activity notifications emails are delayed. 
* Cost Posture AWS Organization view shows "No Records Found" instead of listing the linked accounts.
* Terraform template execution is completed but the status is not updated in Test Customer 1.
