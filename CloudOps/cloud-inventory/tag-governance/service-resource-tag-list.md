---
title: Service Resource Tag List
excerpt: >-
  A comprehensive overview of resources that aid in the discovery and
  remediation of tagging across all cloud providers.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
category:
  uri: CloudOps
---
Please refer to the tables listed below to get an overview of which resources are supported as part of inventory discovery and remediation via the **Tag Governance** feature in the platform.

> 🚧 Note:
>
> Tag remediation is not available for all resources, which is why some are not listed here.

# AWS

| Service Name | Resource Category        | Resource Type            | Resource                                 |
| ------------ | ------------------------ | ------------------------ | ---------------------------------------- |
| AWS          | Compute                  | EC2                      | Key Pairs                                |
| AWS          | Storage                  | EBS                      | Volumes                                  |
| AWS          | Compute                  | EC2                      | Instances                                |
| AWS          | Storage                  | EBS                      | Snapshots                                |
| AWS          | Compute                  | EC2                      | Security\_Groups                         |
| AWS          | Compute                  | EC2                      | Elastic IPs                              |
| AWS          | Compute                  | EC2                      | Own\_Private\_Images                     |
| AWS          | Compute                  | EC2                      | Shared Private Images                    |
| AWS          | Network                  | VPC                      | Network\_Interfaces                      |
| AWS          | Network                  | VPC                      | Subnets                                  |
| AWS          | Network                  | VPC                      | VPC                                      |
| AWS          | Network                  | VPC                      | Route\_Tables                            |
| AWS          | Network                  | VPC                      | Internet\_Gateways                       |
| AWS          | Network                  | VPC                      | Egress\_Only\_Internet\_Gateways         |
| AWS          | Network                  | VPC                      | DHCP\_Options                            |
| AWS          | Network                  | VPC                      | Vpc\_Endpoints                           |
| AWS          | Network                  | VPC                      | Vpc\_Endpoint\_Services                  |
| AWS          | Network                  | VPC                      | Nat\_Gateways                            |
| AWS          | Network                  | VPC                      | Vpc\_Peering\_Connections                |
| AWS          | Network                  | VPC                      | Network\_Acls                            |
| AWS          | Network                  | VPN                      | Customer\_Gateways                       |
| AWS          | Network                  | VPN                      | VPN\_Gateways                            |
| AWS          | Network                  | VPN                      | Site-to-Site\_VPN\_Connections           |
| AWS          | Network                  | VPN                      | Client\_VPN\_Endpoints                   |
| AWS          | Network                  | VPC                      | Transit\_Gateways                        |
| AWS          | Network                  | VPC                      | Transit\_Gateway\_Route\_Tables          |
| AWS          | Network                  | Traffic\_Mirroring       | Mirror\_Sessions                         |
| AWS          | Network                  | Traffic\_Mirroring       | Mirror\_Target                           |
| AWS          | Network                  | VPC                      | Transit\_Gateway\_Attachments            |
| AWS          | Storage                  | S3                       | Buckets                                  |
| AWS          | Machine\_Learning        | Amazon\_Bedrock          | Bedrock\_Model\_Customization\_Jobs      |
| AWS          | Machine\_Learning        | Amazon\_Bedrock          | Bedrock\_Custom\_Models                  |
| AWS          | Container                | ECS                      | Cluster                                  |
| AWS          | Container                | ECS                      | Cluster\_Task                            |
| AWS          | Container                | ECS                      | Cluster\_Service                         |
| AWS          | Container                | ECS                      | Container\_Instances                     |
| AWS          | Identity                 | IAM                      | IAM\_LocalManagedPolicy                  |
| AWS          | Identity                 | IAM                      | IAM\_Users                               |
| AWS          | Identity                 | IAM                      | IAM\_Roles                               |
| AWS          | Compute                  | EC2                      | Load\_Balancers                          |
| AWS          | Compute                  | EC2                      | Classic\_Load\_Balancers                 |
| AWS          | Compute                  | EC2                      | Reserved\_Instances                      |
| AWS          | Application\_Integration | SNS                      | Topics                                   |
| AWS          | Compute                  | Lambda                   | Functions                                |
| AWS          | Compute                  | EC2                      | Spot\_Fleet\_Requests                    |
| AWS          | Compute                  | EC2                      | Spot\_Instance\_Requests                 |
| AWS          | Databases                | RDS                      | Databases                                |
| AWS          | Databases                | RDS                      | DB\_Snapshots                            |
| AWS          | Databases                | RDS                      | Reserved\_DBInstances                    |
| AWS          | Databases                | RDS                      | Subnet\_Groups                           |
| AWS          | Databases                | RDS                      | Parameter\_Groups                        |
| AWS          | Databases                | RDS                      | Option\_Groups                           |
| AWS          | Databases                | RDS                      | DB\_SecurityGroups                       |
| AWS          | Databases                | RDS                      | DBClusterSnapshot                        |
| AWS          | Databases                | RDS                      | DB\_Cluster                              |
| AWS          | Databases                | Neptune                  | Neptune\_DB\_Cluster                     |
| AWS          | Databases                | Neptune                  | DBParameterGroup                         |
| AWS          | Databases                | Neptune                  | DBClusterParameterGroup                  |
| AWS          | Databases                | Neptune                  | DBSubnetGroup                            |
| AWS          | Databases                | Neptune                  | DBInstance                               |
| AWS          | Databases                | Neptune                  | DBClusterSnapshot                        |
| AWS          | Databases                | Amazon\_DocumentDB       | DocumentDB\_Cluster                      |
| AWS          | Databases                | Amazon\_DocumentDB       | DocumentDB\_ClusterSnapshot              |
| AWS          | Databases                | Amazon\_DocumentDB       | DocumentDB\_SubnetGroup                  |
| AWS          | Databases                | Amazon\_DocumentDB       | DocumentDB\_ClusterParameterGroup        |
| AWS          | Databases                | Amazon\_DocumentDB       | DocumentDB\_EventSubscription            |
| AWS          | Content\_Delivery        | CloudFront               | Web\_Distributions                       |
| AWS          | Content\_Delivery        | CloudFront               | Streaming\_Distributions                 |
| AWS          | Network                  | Route53                  | Hosted\_Zones                            |
| AWS          | Network                  | Route53                  | Health\_Checks                           |
| AWS          | Databases                | ElastiCache              | Cache\_SecurityGroups                    |
| AWS          | Databases                | ElastiCache              | Cache\_ParameterGroups                   |
| AWS          | Databases                | ElastiCache              | Cache\_SubnetGroups                      |
| AWS          | Databases                | ElastiCache              | Cache\_Clusters                          |
| AWS          | Databases                | ElastiCache              | Reserved\_CacheNodes                     |
| AWS          | Databases                | ElastiCache              | CacheCluster\_Snapshots                  |
| AWS          | Databases                | Redshift                 | Redshift\_Clusters                       |
| AWS          | Databases                | Redshift                 | Redshift\_Cluster\_Snapshots             |
| AWS          | Databases                | Redshift                 | Cluster\_SubnetGroups                    |
| AWS          | Databases                | Redshift                 | Cluster\_SecurityGroups                  |
| AWS          | Databases                | Redshift                 | Redshift\_Usage\_Limits                  |
| AWS          | Compute                  | Lightsail                | Lightsail\_Instances                     |
| AWS          | Compute                  | Lightsail                | Lightsail\_Databases                     |
| AWS          | Compute                  | Lightsail                | Lightsail\_DatabaseSnapshots             |
| AWS          | Compute                  | Lightsail                | Lightsail\_StaticIps                     |
| AWS          | Compute                  | Lightsail                | Lightsail\_Storages                      |
| AWS          | Compute                  | Lightsail                | Lightsail\_InstanceSnapshots             |
| AWS          | Compute                  | Lightsail                | Lightsail\_LoadBalancers                 |
| AWS          | Compute                  | Lightsail                | Lightsail\_DiskSnapshots                 |
| AWS          | Compute                  | Lightsail                | Lightsail\_Domains                       |
| AWS          | Governance               | AWS\_Config              | AWS:EC2:FlowLog                          |
| AWS          | Governance               | AWS\_Config              | AWS:Redshift:ClusterParameterGroup       |
| AWS          | Governance               | AWS\_Config              | AWS:Redshift:EventSubscription           |
| AWS          | Governance               | AWS\_Config              | AWS:WAF:RateBasedRule                    |
| AWS          | Governance               | AWS\_Config              | AWS:WAFRegional:RateBasedRule            |
| AWS          | Governance               | AWS\_Config              | AWS:WAFRegional:Rule                     |
| AWS          | Governance               | AWS\_Config              | AWS:WAFRegional:RuleGroup                |
| AWS          | Governance               | AWS\_Config              | AWS:CodePipeline:Pipeline                |
| AWS          | Governance               | AWS\_Config              | AWS:ServiceCatalog:CloudFormationProduct |
| AWS          | Governance               | AWS\_Organizations       | Accounts                                 |
| AWS          | Governance               | Cloudwatch               | Alarm\_Configurations                    |
| AWS          | End\_User\_Computing     | Workspaces               | Workspaces                               |
| AWS          | End\_User\_Computing     | Workspaces               | Directories                              |
| AWS          | End\_User\_Computing     | Workspaces               | Custom\_Bundles                          |
| AWS          | End\_User\_Computing     | Workspaces               | Images                                   |
| AWS          | End\_User\_Computing     | AppStream                | Stack                                    |
| AWS          | End\_User\_Computing     | AppStream                | Fleet                                    |
| AWS          | Identity                 | Directory                | Directories                              |
| AWS          | Network                  | AWS\_Direct\_Connect     | Connection                               |
| AWS          | Network                  | AWS\_Direct\_Connect     | Virtual\_Interface                       |
| AWS          | Network                  | AWS\_Direct\_Connect     | Virtual\_Gateways                        |
| AWS          | Storage                  | EFS                      | File\_systems                            |
| AWS          | Compute                  | Elastic\_Beanstalk       | Environment                              |
| AWS          | Compute                  | Elastic\_Beanstalk       | Application                              |
| AWS          | Databases                | DynamoDB                 | Table                                    |
| AWS          | Compute                  | EKS                      | Kubernetes\_Cluster                      |
| AWS          | Compute                  | EKS                      | NodeGroups                               |
| AWS          | Governance               | AutoScaling              | AutoScaling\_Groups                      |
| AWS          | Network                  | APIGateway               | ApiGateway\_RestApi                      |
| AWS          | Analytics                | Kinesis                  | Stream                                   |
| AWS          | Security\_Compliance     | Key\_Management\_Service | Key                                      |
| AWS          | Security\_Compliance     | Secrets\_Manager         | Secret                                   |
| AWS          | Governance               | CloudTrail               | Trail                                    |
| AWS          | Governance               | Systems\_Manager         | Parameter                                |
| AWS          | Governance               | Systems\_Manager         | Document                                 |
| AWS          | Governance               | Cloudformation           | Stack                                    |
| AWS          | Security\_Compliance     | WAF                      | WebACL                                   |
| AWS          | Security\_Compliance     | WAF                      | RuleGroups                               |
| AWS          | Security\_Compliance     | WAF                      | RegexPatterns                            |
| AWS          | Security\_Compliance     | WAF                      | IPSets                                   |
| AWS          | Governance               | Service\_Catalog         | Portfolio                                |
| AWS          | Migration                | Transfer\_Family         | Servers                                  |
| AWS          | Security\_Compliance     | Cognito                  | UserPool                                 |
| AWS          | Security\_Compliance     | Cognito                  | IdentityPool                             |
| AWS          | Analytics                | Athena                   | WorkGroup                                |
| AWS          | Developer\_Tools         | CodeBuild                | Project                                  |
| AWS          | Analytics                | EMR                      | Clusters                                 |
| AWS          | Storage                  | AWS\_Backup              | BackupVault                              |
| AWS          | Databases                | Amazon\_QLDB             | Ledger                                   |
| AWS          | Application\_Integration | Amazon\_MQ               | Broker                                   |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | NotebookInstance                         |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Training\_Jobs                           |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Endpoint                                 |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Pipelines                                |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Domain                                   |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | HyperParameter\_Tuning\_Job              |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Model                                    |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Endpoint\_Config                         |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Transform\_Job                           |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Image                                    |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Algorithm                                |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Cluster                                  |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Compilation\_Job                         |
| AWS          | Machine\_Learning        | Amazon\_SageMaker        | Project                                  |
| AWS          | Application\_Integration | Step\_Functions          | Activity                                 |
| AWS          | Application\_Integration | Step\_Functions          | StateMachine                             |
| AWS          | Analytics                | AWS\_Glue                | Crawler                                  |
| AWS          | Analytics                | AWS\_Glue                | Job                                      |
| AWS          | Analytics                | AWS\_AppSync             | AppSync\_API                             |
| AWS          | Machine\_Learning        | Amazon\_Lex              | Bots                                     |
| AWS          | Analytics                | Data\_Pipeline           | Pipeline                                 |
| AWS          | Analytics                | MSK                      | Kafka\_Cluster                           |
| AWS          | Compute                  | Batch                    | ComputeEnvironment                       |
| AWS          | Compute                  | Batch                    | JobQueue                                 |
| AWS          | Compute                  | Batch                    | JobDefinition                            |
| AWS          | Governance               | Cloudwatch               | Synthetic-Canaries                       |
| AWS          | Compute                  | ECR\_private\_repository | Repository\_private                      |
| AWS          | Databases                | DMS                      | ReplicationTasks                         |
| AWS          | Databases                | DMS                      | ReplicationSubnetGroups                  |
| AWS          | Databases                | DMS                      | ReplicationInstances                     |
| AWS          | Databases                | DMS                      | EventSubscriptions                       |
| AWS          | Databases                | DMS                      | Certificates                             |
| AWS          | Databases                | DMS                      | Endpoints                                |
| AWS          | Developer\_Tools         | AWS\_XRay                | Groups                                   |
| AWS          | Developer\_Tools         | AWS\_XRay                | Sampling\_Rules                          |
| AWS          | Security\_Compliance     | GuardDuty                | Detector                                 |
| AWS          | Security\_Compliance     | Certificate\_Manager     | Certificate                              |
| AWS          | Storage                  | Fsx                      | FileSystem                               |
| AWS          | Storage                  | Fsx                      | Backups                                  |
| AWS          | Developer\_Tools         | CodeArtifact             | Domains                                  |
| AWS          | Storage                  | Storage\_Gateway         | Gateway                                  |
| AWS          | Network                  | Route53\_Resolver        | Resolver\_Outbound\_Endpoint             |
| AWS          | Network                  | Route53\_Resolver        | Resolver\_Inbound\_Endpoint              |
| AWS          | Network                  | Route53\_Resolver        | Resolver\_Endpoint\_Rule                 |
| AWS          | Compute                  | EC2                      | Host                                     |
| AWS          | Governance               | Cloudwatch               | LogStream                                |
| AWS          | Security\_Compliance     | Certificate\_Manager     | Private\_Certificate\_Authority          |
| AWS          | Management\_Tools        | Resource\_Groups         | Saved\_Resource\_Groups                  |
| AWS          | Customer\_Engagement     | SES                      | Configuration\_Set                       |
| AWS          | Machine\_Learning        | Amazon\_Bedrock          | Bedrock\_Agents                          |
| AWS          | Machine\_Learning        | Amazon\_Bedrock          | Bedrock\_Knowledge\_Bases                |

# Azure

| Service Name | Resource Category     | Resource Type                       | Resource                            |
| ------------ | --------------------- | ----------------------------------- | ----------------------------------- |
| Azure        | Compute               | Images                              | Images                              |
| Azure        | Compute               | Virtual\_Machines                   | Virtual\_Machine\_Scale\_Sets       |
| Azure        | Compute               | Virtual\_Machines                   | Virtual\_Machines                   |
| Azure        | Compute               | Virtual\_Machines                   | Virtual\_Machines\_Extensions       |
| Azure        | Compute               | Others                              | Availability\_Sets                  |
| Azure        | Web                   | App\_Services                       | Web\_Apps                           |
| Azure        | Web                   | App\_Services                       | Appservice\_Plan                    |
| Azure        | Container             | Container\_Registry                 | Replication                         |
| Azure        | Container             | Container\_Instances                | Container\_Groups                   |
| Azure        | Container             | Azure\_Kubernetes\_Service          | Cluster                             |
| Azure        | Container             | Azure\_Kubernetes\_Service          | Agent\_Pools                        |
| Azure        | Network               | Virtual\_Networks                   | DDoS\_Protection\_Plan              |
| Azure        | Network               | Virtual\_Networks                   | Nat\_Gateways                       |
| Azure        | Databases             | Servers                             | PGSQL                               |
| Azure        | Databases             | Servers                             | Elastic\_Pools                      |
| Azure        | Databases             | Databases                           | MS-SQL\_DB                          |
| Azure        | Storage               | Accounts                            | Storage\_Accounts                   |
| Azure        | Compute               | Resource\_Group                     | Resource\_Groups                    |
| Azure        | Integration           | API\_Management                     | Service\_List                       |
| Azure        | Analytics             | Data\_Factory                       | Factories                           |
| Azure        | Network               | Express\_Route                      | Express\_Route\_Circuits            |
| Azure        | Integration           | Logic\_Apps                         | Workflows                           |
| Azure        | Integration           | Logic\_Apps                         | Integration\_Account                |
| Azure        | Databases             | Cosmos\_DB                          | Database\_Accounts                  |
| Azure        | IoT                   | Stream\_Analytics                   | Jobs                                |
| Azure        | Network               | Virtual\_WAN                        | Virtual\_WAN                        |
| Azure        | Security              | Key\_Vault                          | Vaults                              |
| Azure        | Network               | Firewall                            | Azure\_Firewall                     |
| Azure        | Network               | Front\_Door                         | Front\_Doors                        |
| Azure        | Web                   | CDN                                 | Profiles                            |
| Azure        | Web                   | CDN                                 | Profile\_Endpoints                  |
| Azure        | Databases             | Azure\_Cache\_Redis                 | Redis                               |
| Azure        | Databases             | Azure\_Cache\_Redis                 | Redis\_Enterprise                   |
| Azure        | Management\_Tools     | Automation                          | Automation\_Account                 |
| Azure        | Management\_Tools     | Automation                          | Runbook                             |
| Azure        | Analytics             | Event\_Hubs                         | Event\_Hub\_Namespaces              |
| Azure        | Integration           | Service\_bus                        | Service\_Bus\_Namespaces            |
| Azure        | Analytics             | Azure\_Synapse\_Analytics           | Azure\_Synapse\_Analytics           |
| Azure        | Analytics             | Azure\_Synapse\_Analytics           | Azure\_Synapse\_SQL\_Pools          |
| Azure        | Databases             | Azure\_SQL\_Managed\_Instance       | SQL\_Managed\_Instances             |
| Azure        | Databases             | Azure\_SQL\_Managed\_Instance       | SQL\_Managed\_Instances\_DB         |
| Azure        | IoT                   | Event\_Grid                         | Topics                              |
| Azure        | Analytics             | Azure\_Databricks                   | Databricks\_Workspaces              |
| Azure        | Databases             | Azure\_Database\_Migration\_Service | Azure\_Database\_Migration\_Service |
| Azure        | AI\_Machine\_Learning | Azure\_Machine\_Learning            | Workspaces                          |
| Azure        | AI\_Machine\_Learning | Azure\_Machine\_Learning            | Endpoints                           |
| Azure        | AI\_Machine\_Learning | Azure\_Machine\_Learning            | Deployments                         |
| Azure        | AI\_Machine\_Learning | Azure\_AI\_Services                 | Azure\_OpenAI                       |
| Azure        | MachineLearning       | Bot\_Services                       | Bot\_Services                       |
| Azure        | IoT                   | IoT\_Hub                            | IoT\_Hub                            |
| Azure        | Network               | Azure\_Private\_Link                | Private\_Endpoint                   |
| Azure        | Network               | Network\_Watcher                    | Watcher                             |
| Azure        | Compute               | Virtual\_Machines                   | Azure\_Arc\_Virtual\_Machines       |
| Azure        | Management\_Tools     | Azure\_Monitor                      | Alerts\_Config                      |
| Azure        | Analytics             | Log\_Analytics\_Workspaces          | Workspaces                          |
| Azure        | Management\_Tools     | Azure\_Monitor                      | Workbooks                           |
| Azure        | Network               | Public\_IP                          | Public\_IP\_Prefixes                |
| Azure        | Compute               | Restore\_Point                      | Restore\_Point\_Collection          |
| Azure        | Databases             | Servers                             | MariaDB                             |
| Azure        | Management\_Tools     | Desktop\_Virtualization             | HostPools                           |
| Azure        | Management\_Tools     | Desktop\_Virtualization             | Application\_Groups                 |
| Azure        | Network               | DNS\_Forwarding\_Rulesets           | DNS\_Forwarding\_Rulesets           |
| Azure        | Network               | DNS\_Resolvers                      | DNS\_Resolvers                      |
| Azure        | Network               | DNS\_Resolvers                      | Resolver\_Inbound\_Endpoints        |
| Azure        | Network               | DNS\_Resolvers                      | Resolver\_Outbound\_Endpoints       |
| Azure        | Network               | Private\_DNS\_Zones                 | Private\_DNS\_Zones                 |
| Azure        | Network               | Private\_DNS\_Zones                 | Private\_DNS\_Zone\_Network\_Links  |
| Azure        | Network               | DNS\_Zones                          | DNS\_Zones                          |
| Azure        | Storage               | File\_Storage                       | NetApp                              |
| Azure        | Storage               | File\_Storage                       | Capacity\_Pools                     |
| Azure        | Databases             | Servers                             | PGSQL\_Flexi\_Servers               |
| Azure        | Databases             | Servers                             | MySQL\_Flexi\_Servers               |
| Azure        | Analytics             | Analysis\_Services                  | Analysis\_Services\_Servers         |
| Azure        | Network               | Virtual\_Networks                   | Bastion\_Hosts                      |

# GCP

| Service Name | Resource Category    | Resource Type                   | Resource                          |
| ------------ | -------------------- | ------------------------------- | --------------------------------- |
| GCP          | Compute              | Compute\_Engine                 | VM\_Instances                     |
| GCP          | Compute              | Compute\_Engine                 | Disks                             |
| GCP          | Compute              | Compute\_Engine                 | Images                            |
| GCP          | Compute              | Compute\_Engine                 | Snapshots                         |
| GCP          | Storage              | Bucket                          | Buckets                           |
| GCP          | Networking           | VPC                             | External\_Vpn\_Gateways           |
| GCP          | Networking           | VPC                             | Global\_Addresses                 |
| GCP          | Compute              | App\_Engine                     | Services                          |
| GCP          | Databases            | Bigtable                        | Bigtable\_Instances               |
| GCP          | Databases            | Spanner                         | Spanner\_Instances                |
| GCP          | Databases            | SQL                             | SQL\_Instances                    |
| GCP          | Storage              | FileStore                       | FileStore\_Instances              |
| GCP          | Storage              | FileStore                       | FileStore\_Enterprise\_Instances  |
| GCP          | Compute              | Compute\_Engine                 | Cloud\_Function\_List             |
| GCP          | Compute              | Compute\_Engine                 | Address                           |
| GCP          | Compute              | Compute\_Engine                 | Cloud\_Run\_Services              |
| GCP          | Big\_Data            | Composer                        | Environments                      |
| GCP          | Databases            | Memory\_Store                   | Redis                             |
| GCP          | Big\_Data            | Pub\_Sub                        | Subscriptions                     |
| GCP          | Compute              | Kubernetes\_Engine              | Clusters                          |
| GCP          | Big\_Data            | Big\_Query                      | Datasets                          |
| GCP          | Big\_Data            | Big\_Query                      | Tables                            |
| GCP          | Databases            | Memory\_Store                   | Memcached                         |
| GCP          | Storage              | Storage\_Disks                  | Regional\_Disks                   |
| GCP          | Security\_Compliance | Key\_Management\_Service        | Crypto\_Keys                      |
| GCP          | Big\_Data            | Dataproc                        | Metastore\_Service                |
| GCP          | Big\_Data            | Data\_Fusion                    | Data\_Fusion\_Instances           |
| GCP          | Security             | Certificate\_Authority\_Service | CA\_Pools                         |
| GCP          | Security             | Certificate\_Authority\_Service | Certificate\_Authority            |
| GCP          | Security             | Certificate\_Authority\_Service | Certificate\_Templates            |
| GCP          | CI\_CD               | Artifact\_Registry              | Repositories                      |
| GCP          | Tools                | Deployment\_Manager             | Deployments                       |
| GCP          | Analytics            | Healthcare                      | Healthcare\_Consent\_Data\_Stores |
| GCP          | Analytics            | Healthcare                      | Healthcare\_Dicom\_Data\_Stores   |
| GCP          | Analytics            | Healthcare                      | Healthcare\_Fhir\_Data\_Stores    |
| GCP          | Analytics            | Healthcare                      | Healthcare\_Hl7V2\_Data\_Stores   |

# OCI

| Service Name | Resource Category                  | Resource Type              | Resource                          |
| ------------ | ---------------------------------- | -------------------------- | --------------------------------- |
| OCI          | Compute                            | Compute                    | Instances                         |
| OCI          | Compute                            | Compute                    | Dedicated\_VM\_Host               |
| OCI          | Compute                            | Compute                    | Instance\_Configuration           |
| OCI          | Compute                            | Compute                    | Instance\_Pools                   |
| OCI          | Compute                            | Compute                    | Images                            |
| OCI          | Developer\_Services                | Containers                 | Container\_Repository             |
| OCI          | Analytics\_AI                      | Data\_Lake                 | Data\_Flow                        |
| OCI          | Networking                         | DNS\_Management            | Zones                             |
| OCI          | Networking                         | DNS\_Management            | Private\_Zones                    |
| OCI          | Developer\_Services                | Functions                  | Applications                      |
| OCI          | Identity\_Security                 | Identity                   | Users                             |
| OCI          | Identity\_Security                 | Identity                   | Groups                            |
| OCI          | Identity\_Security                 | Identity                   | Policies                          |
| OCI          | Identity\_Security                 | Identity                   | Domains                           |
| OCI          | Networking                         | Load\_Balancers            | Load\_Balancer                    |
| OCI          | Networking                         | Virtual\_Cloud\_Networks   | VCN                               |
| OCI          | Networking                         | Customer\_Connectivity     | Dynamic\_Routing\_Gateway         |
| OCI          | Networking                         | Virtual\_Cloud\_Networks   | Internet\_Gateway                 |
| OCI          | Networking                         | Virtual\_Cloud\_Networks   | LocalPeeringGateways              |
| OCI          | Networking                         | Virtual\_Cloud\_Networks   | Security\_Lists                   |
| OCI          | Networking                         | Virtual\_Cloud\_Networks   | NetworkSecurityGroups             |
| OCI          | Networking                         | Customer\_Connectivity     | Fast\_Connect                     |
| OCI          | Networking                         | Ip\_Management             | Reserved\_Publics\_IPs            |
| OCI          | Networking                         | Virtual\_Cloud\_Networks   | Subnets                           |
| OCI          | Networking                         | Virtual\_Cloud\_Networks   | Nat\_Gateways                     |
| OCI          | Oracle\_DataBase                   | BareMetal\_VM\_Exadata     | ExaData\_infrastructure           |
| OCI          | Oracle\_DataBase                   | BareMetal\_VM\_Exadata     | ExaData\_VM\_Clusters             |
| OCI          | Storage                            | File\_Storage              | File\_Systems                     |
| OCI          | Storage                            | File\_Storage              | Mount\_Targets                    |
| OCI          | Storage                            | Block\_Storage             | Block\_Volumes                    |
| OCI          | Storage                            | Block\_Storage             | Block\_VolumeBackups              |
| OCI          | Identity\_Security                 | Web\_Application\_Firewall | Waf\_Policy                       |
| OCI          | Databases                          | MySQL                      | DB\_Systems                       |
| OCI          | Databases                          | MySQL                      | Backups                           |
| OCI          | Identity\_Security                 | Web\_Application\_Firewall | Firewall                          |
| OCI          | Storage                            | Object\_Storage            | Buckets                           |
| OCI          | Observability\_and\_Management     | Logging                    | Log\_Groups                       |
| OCI          | Observability\_and\_Management     | Logging                    | Unified\_Agent\_Configurations    |
| OCI          | Observability\_and\_Management     | Logging                    | Service\_Connectors               |
| OCI          | Identity\_Security                 | Web\_Application\_Firewall | Waf\_Policies                     |
| OCI          | Identity\_Security                 | Web\_Application\_Firewall | Network\_Address\_List            |
| OCI          | Analytics\_AI                      | Data\_Science              | Data\_Science\_Private\_Endpoints |
| OCI          | Databases                          | Autonomous\_Databases      | Autonomous\_Database              |
| OCI          | Migration\_and\_Disaster\_Recovery | Disaster\_recovery         | DR\_Protection\_Groups            |
| OCI          | Identity\_Security                 | Key\_Secret\_Management    | Vaults                            |
| OCI          | Identity\_Security                 | Key\_Secret\_Management    | Private\_Endpoints                |
