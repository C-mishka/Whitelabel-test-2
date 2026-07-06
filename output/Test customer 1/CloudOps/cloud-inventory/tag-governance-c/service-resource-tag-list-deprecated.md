---
title: Service Resource Tag List (Old)
excerpt: ''
deprecated: true
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: CloudOps
---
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

The following tables provide lists of all the resources for which tag remediation is allowed.

> 🚧 Note:
>
> Tag remediation is not available for other resources, which is why they are not listed here.

## AWS Resources

| Cloud Provider | Resource Category | Resource Type  | Resource Name            |
| -------------- | ----------------- | -------------- | ------------------------ |
| AWS            | Compute           | EC2            | Classic\_Load\_Balancers |
| AWS            | Compute           | EC2            | Elastic IPs              |
| AWS            | Compute           | EC2            | Instances                |
| AWS            | Compute           | EC2            | Own\_Private\_Images     |
| AWS            | Compute           | EC2            | Reserved\_Instances      |
| AWS            | Compute           | EC2            | Security\_Groups         |
| AWS            | Compute           | EC2            | Spot\_Instance\_Requests |
| AWS            | Network           | VPC            | Nat\_Gateways            |
| AWS            | Network           | VPC            | Network\_Interfaces      |
| AWS            | Storage           | EBS            | Snapshots                |
| AWS            | Storage           | EBS            | Volumes                  |
| AWS            | Storage           | S3             | Buckets                  |
| AWS            | Compute           | EC2            | Load Balancers           |
| AWS            | Compute           | EC2            | Load Balancersv2         |
| AWS            | Compute           | EKS            | Cluster                  |
| AWS            | Compute           | EKS            | Kubernetes Cluster       |
| AWS            | Compute           | Lambda         | Functions                |
| AWS            | Container         | ECS            | Cluster                  |
| AWS            | Databases         | RDS            | Databases                |
| AWS            | Network           | VPC            | Subnets                  |
| AWS            | Network           | VPC            | VPC                      |
| AWS            | Storage           | Fsx            | FileSystem               |
| AWS            | Governance        | Cloudformation | Stack                    |
| AWS            | Governance        | CloudTrail     | Trail                    |

## Azure Resources

| Cloud Provider | Resource Category | Resource Type              | Resource Name                         |
| -------------- | ----------------- | -------------------------- | ------------------------------------- |
| Azure          | Compute           | Resource group             | Resource group                        |
| Azure          | Network           | Virtual Networks           | Network Security Group                |
| Azure          | Network           | Virtual Networks           | Public IP address                     |
| Azure          | Network           | Network watcher            | Watcher                               |
| Azure          | Network           | Routes                     | Route Table                           |
| Azure          | Network           | Private DNS Zones          | Private DNS Zone network links        |
| Azure          | Network           | Traffic Manager            | Traffic manager profile               |
| Azure          | Database          | PostgreSQL                 | Azure Database for PostgreSQL servers |
| Azure          | Database          | SQL                        | SQL servers                           |
| Azure          | Database          | Cache                      | Azure Cache for Redis                 |
| Azure          | Management Tools  | Automation                 | Azure automation account              |
| Azure          | Web               | App\_Services              | Azure Functions                       |
| Azure          | Web               | CDN                        | Profile Endpoints                     |
| Azure          | Storage           | Accounts                   | Storage Accounts Containers           |
| Azure          | Storage           | Accounts                   | Storage Accounts Containers Blobs     |
| Azure          | Container         | Azure Kubernetes Service   | Agent Pools                           |
| Azure          | Container         | Azure Kubernetes Service   | Cluster                               |
| Azure          | Container         | Azure Kubernetes Service   | Snapshots                             |
| Azure          | Container         | Container Instances        | Container Groups                      |
| Azure          | Container         | Container Instances        | Containers                            |
| Azure          | Container         | Container Registry         | Registry                              |
| Azure          | Container         | Container Services         | Container Services                    |
| Azure          | Databases         | Azure SQL Managed Instance | SQL Managed Instances                 |
| Azure          | Databases         | Azure SQL Managed Instance | SQL Managed Instances DB              |
| Azure          | Databases         | Azure SQL Managed Instance | SQL Managed Instances LT Backup       |
| Azure          | Databases         | Databases                  | Database Blob                         |
| Azure          | Databases         | Databases                  | Long Term Retention Backups           |
| Azure          | Databases         | Databases                  | MS-SQL DB                             |
| Azure          | Databases         | Databases                  | Replica Server                        |
| Azure          | Network           | Application Gateway        | Application Gateway                   |
| Azure          | Network           | Azure Private Link         | Private Endpoint                      |
| Azure          | Network           | Firewall                   | Azure Firewall                        |
| Azure          | Network           | Front Door                 | Front Doors                           |
| Azure          | Network           | Load Balancers             | Load Balancer BackendPool             |
| Azure          | Analytics         | Data Factory               | Factories                             |
| Azure          | Compute           | Compute                    | Availability Sets                     |
| Azure          | Compute           | Virtual Machines           | Virtual Machine Scale Sets            |
| Azure          | Compute           | Restore Point              | Restore Point Collection              |
| Azure          | Integration       | Logic Apps                 | Integration Account                   |
| Azure          | Integration       | Logic Apps                 | Workflows                             |
| Azure          | Security          | Key Vault                  | Vaults                                |
| Azure          | Network           | Load Balancers             | Load Balancer                         |
| Azure          | Storage           | Recovery Services          | Recovery Service Vaults               |
| Azure          | Storage           | Storage Disks              | Disks                                 |
| Azure          | Web               | App Services               | Appservice Plan                       |
| Azure          | Analytics         | Log Analytics Workspaces   | Workspaces                            |
| Azure          | Compute           | Images                     | Images                                |
| Azure          | Compute           | Virtual Machines           | Virtual Machines                      |
| Azure          | Storage           | Accounts                   | Storage Accounts                      |

## GCP Resources

| Cloud Provider | Resource Category    | Resource Type                   | Resource Name                     |
| -------------- | -------------------- | ------------------------------- | --------------------------------- |
| GCP            | Big\_Data            | Big\_Query                      | Datasets                          |
| GCP            | Big\_Data            | Pub\_Sub                        | Subscriptions                     |
| GCP            | Big\_Data            | Composer                        | Environments                      |
| GCP            | Big\_Data            | Dataproc                        | Metastore\_service                |
| GCP            | Big\_Data            | Data\_Fusion                    | Data\_Fusion\_Instances           |
| GCP            | Compute              | Compute\_Engine                 | Disks                             |
| GCP            | Compute              | Compute\_Engine                 | Images                            |
| GCP            | Compute              | Compute\_Engine                 | Snapshots                         |
| GCP            | Compute              | Compute\_Engine                 | VM\_Instances                     |
| GCP            | Compute              | Compute\_Engine                 | Nodes                             |
| GCP            | Compute              | Compute\_Engine                 | Machine\_Images                   |
| GCP            | Compute              | Compute\_Engine                 | Address                           |
| GCP            | Compute              | Compute\_Engine                 | Cloud\_Function\_List             |
| GCP            | Compute              | Compute\_Engine                 | Cloud\_Run\_Services              |
| GCP            | Compute              | App\_Engine                     | Services                          |
| GCP            | Compute              | App\_Engine                     | App\_Service\_Instances           |
| GCP            | Compute              | Kubernetes\_Engine              | Clusters                          |
| GCP            | Databases            | Bigtable                        | Bigtable\_Instances               |
| GCP            | Databases            | Spanner                         | Spanner\_Instances                |
| GCP            | Databases            | SQL                             | SQL\_Instances                    |
| GCP            | Storage              | Bucket                          | Buckets                           |
| GCP            | Networking           | VPC                             | External\_Vpn\_Gateways           |
| GCP            | Networking           | VPC                             | Global\_Addresses                 |
| GCP            | Networking           | Cloud\_DNS                      | Managed\_Zones                    |
| GCP            | Databases            | Memory\_Store                   | Redis                             |
| GCP            | Databases            | Memory\_Store                   | Memcached                         |
| GCP            | Storage              | FileStore                       | FileStore\_Instances              |
| GCP            | Storage              | FileStore                       | FileStore\_Enterprise\_Instances  |
| GCP            | Tools                | Deployment\_Manager             | Deployments                       |
| GCP            | Big\_Data            | Composer                        | Environments                      |
| GCP            | CI\_CD               | Artifact\_Registry              | Repositories                      |
| GCP            | Storage              | Storage\_Disks                  | Regional\_Disks                   |
| GCP            | Operations           | Logging                         | Log\_Based\_Metrics               |
| GCP            | Security             | Certificate\_Authority\_Service | Certificate\_Templates            |
| GCP            | Security             | Certificate\_Authority\_Service | CA\_Pools                         |
| GCP            | Security             | Certificate\_Authority\_Service | Certificate\_Authority            |
| GCP            | Security\_Compliance | Key\_Management\_Service        | Key\_Rings                        |
| GCP            | Security\_Compliance | Key\_Management\_Service        | Crypto\_Keys                      |
| GCP            | Analytics            | Healthcare                      | Healthcare\_Consent\_Data\_Stores |
| GCP            | Analytics            | Healthcare                      | Healthcare\_Dicom\_Data\_Stores   |
| GCP            | Analytics            | Healthcare                      | Healthcare\_Fhir\_Data\_Stores    |
| GCP            | Analytics            | Healthcare                      | Healthcare\_Hl7V2\_Data\_Stores   |

## OCI Resources

| Cloud Provider | Resource Category              | Resource Type            | Resource Name             |
| -------------- | ------------------------------ | ------------------------ | ------------------------- |
| OCI            | Analytics\_AI                  | Data\_Lake               | Data\_Flow                |
| OCI            | Compute                        | Compute                  | Instances                 |
| OCI            | Compute                        | Compute                  | Dedicated\_VM\_Host       |
| OCI            | Compute                        | Compute                  | Instance\_Configuration   |
| OCI            | Compute                        | Compute                  | Instance\_Pools           |
| OCI            | Databases                      | MySQL                    | Backups                   |
| OCI            | Databases                      | MySQL                    | DB\_Systems               |
| OCI            | Databases                      | Oracle\_NoSQL\_Database  | Tables                    |
| OCI            | Developer\_Services            | Containers               | Container\_Registry       |
| OCI            | Developer\_Services            | Functions                | Applications              |
| OCI            | Governance                     | Cost                     | Budget                    |
| OCI            | Identity\_Security             | Identity                 | Groups                    |
| OCI            | Identity\_Security             | Identity                 | Policies                  |
| OCI            | Identity\_Security             | Identity                 | Users                     |
| OCI            | Identity\_Security             | Scanning                 | HostScan                  |
| OCI            | Identity\_Security             | Scanning                 | PortScan                  |
| OCI            | Networking                     | Customer\_Connectivity   | Dynamic\_Routing\_Gateway |
| OCI            | Networking                     | Customer\_Connectivity   | Fast\_Connect             |
| OCI            | Networking                     | DNS\_Management          | Zones                     |
| OCI            | Networking                     | Ip\_Management           | Reserved\_Publics\_IPs    |
| OCI            | Networking                     | Load\_Balancers          | Load\_Balancer            |
| OCI            | Networking                     | Virtual\_Cloud\_Networks | Internet\_Gateway         |
| OCI            | Networking                     | Virtual\_Cloud\_Networks | LocalPeeringGateways      |
| OCI            | Networking                     | Virtual\_Cloud\_Networks | NetworkSecurityGroups     |
| OCI            | Networking                     | Virtual\_Cloud\_Networks | Security\_Lists           |
| OCI            | Networking                     | Virtual\_Cloud\_Networks | VCN                       |
| OCI            | Notifications                  | Managing                 | Subscriptions             |
| OCI            | Notifications                  | Managing                 | Topics                    |
| OCI            | Observability\_and\_Management | Logging                  | Service\_Connectors       |
| OCI            | Storage                        | Block\_Storage           | Block\_VolumeBackups      |
| OCI            | Storage                        | Block\_Storage           | Block\_Volumes            |
| OCI            | Storage                        | File\_Storage            | File\_Systems             |
| OCI            | Storage                        | File\_Storage            | Mount\_Targets            |
