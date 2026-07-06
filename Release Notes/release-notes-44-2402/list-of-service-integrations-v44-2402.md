---
title: List of Service Integrations (v4.4 - 2402)
excerpt: >-
  Below is a comprehensive list of service integrations supported as of release
  v4.4 (2402), organized by what specific changes were applied in this release.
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
### Provided Missing Tags Support

| Provider | Resource Category | Resource Type | Resource                |
| :------- | :---------------- | :------------ | :---------------------- |
| AWS      | Developer\_Tools  | AWS\_Xray     | Sampling\_Rules         |
| AWS      | Developer\_Tools  | AWS\_Xray     | Groups                  |
| AWS      | Identity          | IAM           | IAM\_LocalManagedPolicy |
| AWS      | Identity          | IAM           | IAM\_AWSManagedPolicy   |
| AWS      | Identity          | IAM           | IAM\_Groups             |
| AWS      | Identity          | IAM           | IAM\_Users              |
| AWS      | Identity          | IAM           | IAM\_Roles              |
| AWS      | Databases         | DMS           | ReplicationSubnetGroups |

### RDS Event Notification Support

| Provider | Resource Category | Resource Type | Resource           |
| :------- | :---------------- | :------------ | :----------------- |
| AWS      | Databases         | RDS           | DB\_Cluster        |
| AWS      | Databases         | RDS           | DB\_SecurityGroups |
| AWS      | Databases         | RDS           | DB\_Snapshots      |
| AWS      | Databases         | RDS           | DBClusterSnapshot  |
| AWS      | Databases         | RDS           | Parameter\_Groups  |

### Enabled Activity and Metrics Support

| Provider | Resource Category     | Resource Type       | Resource                   |
| :------- | :-------------------- | :------------------ | :------------------------- |
| AWS      | AI\_Machine\_Learning | Azure\_AI\_Services | Azure\_OpenAI              |
| AWS      | AI\_Machine\_Learning | Azure\_AI\_Services | Azure\_OpenAI\_Keys        |
| AWS      | AI\_Machine\_Learning | Azure\_AI\_Services | Azure\_OpenAI\_Deployments |
| AWS      | AI\_Machine\_Learning | Azure\_AI\_Services | Azure\_OpenAI\_Models      |

### Inventory and Tagging

| Provider | Resource Category | Resource Type     | Resource                           |
| :------- | :---------------- | :---------------- | :--------------------------------- |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Notebook Instance Lifecycle config |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Training Job                       |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Notebook Instance                  |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Hyper Parameter Tuning Job         |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Batch Transform Job                |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Model                              |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Endpoint Config                    |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Endpoint                           |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Domain                             |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Images                             |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Algortihm                          |
| AWS      | Machine\_Learning | Amazon\_SageMaker | Cluster                            |

### Supported Delete Action

| Provider | Resource Category | Resource Type | Resource        |
| :------- | :---------------- | :------------ | :-------------- |
| GCP      | Compute           | App Engine    | Services        |
| GCP      | Compute           | App Engine    | Firewall\_Rules |

### Supported Manage Tags Action

| Provider | Resource Category | Resource Type                   | Resource               |
| :------- | :---------------- | :------------------------------ | :--------------------- |
| GCP      | Databases         | Bigtable                        | Bigtable\_Instances    |
| GCP      | Security          | Certificate\_Authority\_Service | Certificate\_Templates |

### Full Integration

| Provider | Resource Category       | Resource Type            | Resource                            |
| :------- | :---------------------- | :----------------------- | :---------------------------------- |
| AWS      | Machine\_Learning       | Amazon\_Bedrock          | Bedrock\_Foundation\_Models         |
| AWS      | Machine\_Learning       | Amazon\_Bedrock          | Bedrock\_Custom\_Models             |
| AWS      | Machine\_Learning       | Amazon\_Bedrock          | Bedrock\_Model\_Customization\_Jobs |
| AWS      | Machine\_Learning       | Amazon\_Bedrock          | Bedrock\_Agents                     |
| AWS      | Machine\_Learning       | Amazon\_Bedrock          | Bedrock\_Agent\_Action\_Groups      |
| AWS      | Machine\_Learning       | Amazon\_Bedrock          | Bedrock\_Knowledge\_Bases           |
| AWS      | Machine\_Learning       | Amazon\_Bedrock          | Bedrock\_Data\_Sources              |
| AWS      | Machine\_Learning       | Amazon\_Bedrock          | Bedrock\_Ingestion\_Jobs            |
| AWS      | Network                 | Route53\_Resolver        | Resolver\_Outbound\_Endpoint        |
| AWS      | Network                 | Route53\_Resolver        | Resolver\_Inbound\_Endpoint         |
| AWS      | Customer\_Engagement    | SES                      | Configuration\_Set                  |
| Azure    | AI\_Machine\_Learning   | Azure\_Machine\_Learning | Workspaces                          |
| Azure    | AI\_Machine\_Learning   | Azure\_Machine\_Learning | Deployments                         |
| Azure    | AI\_Machine\_Learning   | Azure\_Machine\_Learning | Models                              |
| Azure    | AI\_Machine\_Learning   | Azure\_Machine\_Learning | Models\_Versions                    |
| Azure    | AI\_Machine\_Learning   | Azure\_Machine\_Learning | Endpoints                           |
| GCP      | CI\_CD                  | Artifact Registry        | Services                            |
| GCP      | CI\_CD                  | Artifact Registry        | Firewall\_Rules                     |
| GCP      | Analytics               | Healthcare               | Datasets                            |
| GCP      | Analytics               | Healthcare               | Healthcare\_Consent\_Data\_Stores   |
| GCP      | Analytics               | Healthcare               | Healthcare\_Dicom\_Data\_Stores     |
| GCP      | Analytics               | Healthcare               | Healthcare\_Fhir\_Data\_Stores      |
| GCP      | Analytics               | Healthcare               | Healthcare\_Hl7V2\_Data\_Stores     |
| GCP      | Tools                   | Deployment\_Manager      | Deployments                         |
| GCP      | Artificial Intelligence | Translation              | Datasets                            |
