---
title: Service Resource Tag List (old)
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

Refer to the following table that provides the list of resources for which tag remediation is allowed.

| Cloud Provider | Resocurce Category             | Resource Type                 | Resource Name                        |
| :------------- | :----------------------------- | :---------------------------- | :----------------------------------- |
| AWS            | Compute                        | EC2                           | Classic\_Load\_Balancers             |
| AWS            | Compute                        | EC2                           | Elastic IPs                          |
| AWS            | Compute                        | EC2                           | Instances                            |
| AWS            | Compute                        | EC2                           | Own\_Private\_Images                 |
| AWS            | Compute                        | EC2                           | Reserved\_Instances                  |
| AWS            | Compute                        | EC2                           | Security\_Groups                     |
| AWS            | Compute                        | EC2                           | Spot\_Instance\_Requests             |
| AWS            | Network                        | VPC                           | Nat\_Gateways                        |
| AWS            | Network                        | VPC                           | Network\_Interfaces                  |
| AWS            | Storage                        | EBS                           | Snapshots                            |
| AWS            | Storage                        | EBS                           | Volumes                              |
| AWS            | Storage                        | S3                            | Buckets                              |
| Azure          | Analytics                      | Log\_Analytics\_Workspaces    | Workspaces                           |
| Azure          | Compute                        | Images                        | Images                               |
| Azure          | Compute                        | Virtual\_Machines             | Virtual\_Machines                    |
| Azure          | Storage                        | Accounts                      | Storage\_Accounts                    |
| Azure          | Web                            | App\_Services                 | Azure\_Functions                     |
| Azure          | Web                            | CDN                           | Profile\_Endpoints                   |
| Azure          | Storage                        | Accounts                      | Storage\_Accounts\_Containers        |
| Azure          | Storage                        | Accounts                      | Storage\_Accounts\_Containers\_Blobs |
| Azure          | Container                      | Azure\_Kubernetes\_Service    | Agent\_Pools                         |
| Azure          | Container                      | Azure\_Kubernetes\_Service    | Cluster                              |
| Azure          | Container                      | Azure\_Kubernetes\_Service    | Snapshots                            |
| Azure          | Container                      | Container\_Instances          | Container\_Groups                    |
| Azure          | Container                      | Container\_Instances          | Containers                           |
| Azure          | Container                      | Container\_Registry           | Registry                             |
| Azure          | Container                      | Container\_Services           | Container\_Services                  |
| Azure          | Databases                      | Azure\_SQL\_Managed\_Instance | SQL\_Managed\_Instances              |
| Azure          | Databases                      | Azure\_SQL\_Managed\_Instance | SQL\_Managed\_Instances\_DB          |
| Azure          | Databases                      | Azure\_SQL\_Managed\_Instance | SQL\_Managed\_Instances\_LT\_Backup  |
| Azure          | Databases                      | Databases                     | Database\_Blob                       |
| Azure          | Databases                      | Databases                     | Long\_Term\_Retention\_Backups       |
| Azure          | Databases                      | Databases                     | MS-SQL\_DB                           |
| Azure          | Databases                      | Databases                     | Replica\_Server                      |
| Azure          | Network                        | Application\_Gateway          | Application\_Gateway                 |
| Azure          | Network                        | Azure\_Private\_Link          | Private\_Endpoint                    |
| Azure          | Network                        | Firewall                      | Azure\_Firewall                      |
| Azure          | Network                        | Front\_Door                   | Front\_Doors                         |
| Azure          | Network                        | Load\_Balancers               | Load\_Balancer\_BackendPool          |
| GCP            | Compute                        | Compute\_Engine               | Disks                                |
| GCP            | Compute                        | Compute\_Engine               | Images                               |
| GCP            | Compute                        | Compute\_Engine               | Snapshots                            |
| GCP            | Compute                        | Compute\_Engine               | VM\_Instances                        |
| GCP            | Big\_Data                      | Big\_Query                    | Datasets                             |
| GCP            | Big\_Data                      | Pub\_Sub                      | Subscriptions                        |
| GCP            | Big\_Data                      | Pub\_Sub                      | Topics                               |
| GCP            | Compute                        | App\_Engine                   | Services                             |
| GCP            | Compute                        | Compute\_Engine               | Cloud\_Function\_List                |
| GCP            | Compute                        | Compute\_Engine               | Cloud\_Run\_Services                 |
| GCP            | Compute                        | Compute\_Engine               | Instance\_Templates                  |
| GCP            | Compute                        | Kubernetes\_Engine            | Clusters                             |
| GCP            | Databases                      | Bigtable                      | Bigtable\_Instances                  |
| GCP            | Databases                      | Spanner                       | Spanner\_Instances                   |
| GCP            | Databases                      | SQL                           | SQL\_Instances                       |
| GCP            | Storage                        | Bucket                        | Buckets                              |
| OCI            | Compute                        | Compute                       | Instances                            |
| OCI            | Analytics\_AI                  | Data\_Lake                    | Data\_Flow                           |
| OCI            | Compute                        | Compute                       | Dedicated\_VM\_Host                  |
| OCI            | Compute                        | Compute                       | Instance\_Configuration              |
| OCI            | Compute                        | Compute                       | Instance\_Pools                      |
| OCI            | Databases                      | MySQL                         | Backups                              |
| OCI            | Databases                      | MySQL                         | DB\_Systems                          |
| OCI            | Databases                      | Oracle\_NoSQL\_Database       | Tables                               |
| OCI            | Developer\_Services            | Containers                    | Container\_Registry                  |
| OCI            | Developer\_Services            | Functions                     | Applications                         |
| OCI            | Governance                     | Cost                          | Budget                               |
| OCI            | Identity\_Security             | Identity                      | Groups                               |
| OCI            | Identity\_Security             | Identity                      | Policies                             |
| OCI            | Identity\_Security             | Identity                      | Users                                |
| OCI            | Identity\_Security             | Scanning                      | HostScan                             |
| OCI            | Identity\_Security             | Scanning                      | PortScan                             |
| OCI            | Networking                     | Customer\_Connectivity        | Dynamic\_Routing\_Gateway            |
| OCI            | Networking                     | Customer\_Connectivity        | Fast\_Connect                        |
| OCI            | Networking                     | DNS\_Management               | Zones                                |
| OCI            | Networking                     | Ip\_Management                | Reserved\_Publics\_IPs               |
| OCI            | Networking                     | Load\_Balancers               | Load\_Balancer                       |
| OCI            | Networking                     | Virtual\_Cloud\_Networks      | Internet\_Gateway                    |
| OCI            | Networking                     | Virtual\_Cloud\_Networks      | LocalPeeringGateways                 |
| OCI            | Networking                     | Virtual\_Cloud\_Networks      | NetworkSecurityGroups                |
| OCI            | Networking                     | Virtual\_Cloud\_Networks      | Security\_Lists                      |
| OCI            | Networking                     | Virtual\_Cloud\_Networks      | VCN                                  |
| OCI            | Notifications                  | Managing                      | Subscriptions                        |
| OCI            | Notifications                  | Managing                      | Topics                               |
| OCI            | Observability\_and\_Management | Logging                       | Service\_Connectors                  |
| OCI            | Storage                        | Block\_Storage                | Block\_VolumeBackups                 |
| OCI            | Storage                        | Block\_Storage                | Block\_Volumes                       |
| OCI            | Storage                        | File\_Storage                 | File\_Systems                        |
| OCI            | Storage                        | File\_Storage                 | Mount\_Targets                       |

Tag remediation is not available for other resources, that are not listed here.
