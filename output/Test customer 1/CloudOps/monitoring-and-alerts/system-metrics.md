---
title: System Metrics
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
  uri: CloudOps
---
This page provides information about system metrics as per different resource categories. Generally, system metrics are supported by Test Customer 1 for service integration.

# Analytics

| Service | Resource Type              | Resource                   | Metric                                   |
| ------- | -------------------------- | -------------------------- | ---------------------------------------- |
| AWS     | Elasticsearch\_Service     | Domain                     | SysMemoryUtilization                     |
| AWS     | Elasticsearch\_Service     | Domain                     | ReadThroughput                           |
| AWS     | Elasticsearch\_Service     | Domain                     | IndexingRate                             |
| AWS     | Elasticsearch\_Service     | Domain                     | IndexingLatency                          |
| AWS     | Elasticsearch\_Service     | Domain                     | WriteThroughput                          |
| AWS     | Elasticsearch\_Service     | Domain                     | CPUUtilization                           |
| AWS     | Elasticsearch\_Service     | Domain                     | 5xx                                      |
| AWS     | Elasticsearch\_Service     | Domain                     | 4xx                                      |
| AWS     | Elasticsearch\_Service     | Domain                     | AlertingIndexStatus.yellow               |
| AWS     | Elasticsearch\_Service     | Domain                     | AlertingIndexStatus.red                  |
| AWS     | Elasticsearch\_Service     | Domain                     | ClusterIndexWritesBlocked                |
| AWS     | Elasticsearch\_Service     | Domain                     | ClusterUsedSpace                         |
| AWS     | Kinesis                    | Stream                     | PutRecord.Success                        |
| AWS     | Kinesis                    | Stream                     | WriteProvisionedThroughputExceeded       |
| AWS     | Kinesis                    | Stream                     | GetRecords.IteratorAgeMilliseconds       |
| AWS     | Kinesis                    | Stream                     | ReadProvisionedThroughputExceeded        |
| AWS     | Kinesis                    | Stream                     | GetRecords.Success                       |
| AWS     | Kinesis                    | Stream                     | PutRecords.FailedRecords                 |
| AWS     | Kinesis                    | Stream                     | PutRecords.Latency                       |
| AWS     | Kinesis                    | Stream                     | PutRecord.Latency                        |
| AWS     | Kinesis                    | Stream                     | GetRecords.Latency                       |
| AWS     | EMR                        | Clusters                   | IsIdle                                   |
| AWS     | EMR                        | Clusters                   | CoreNodesRunning                         |
| AWS     | EMR                        | Clusters                   | CoreNodesPending                         |
| AWS     | EMR                        | Clusters                   | LiveDataNodes                            |
| AWS     | EMR                        | Clusters                   | MRLostNodes                              |
| AWS     | EMR                        | Clusters                   | MRUnhealthyNodes                         |
| AWS     | EMR                        | Clusters                   | HDFSUtilization                          |
| AWS     | EMR                        | Clusters                   | TotalLoad                                |
| AWS     | EMR                        | Clusters                   | MemoryAvailableMB                        |
| AWS     | EMR                        | Clusters                   | YARNMemoryAvailablePercentage            |
| AWS     | EMR                        | Clusters                   | CapacityRemainingGB                      |
| AWS     | EMR                        | Clusters                   | CorruptBlocks                            |
| AWS     | EMR                        | Clusters                   | AppsFailed                               |
| AWS     | EMR                        | Clusters                   | AppsKilled                               |
| AWS     | AWS\_AppSync               | AppSync\_API               | 4XXError                                 |
| AWS     | AWS\_AppSync               | AppSync\_API               | 5XXError                                 |
| AWS     | AWS\_AppSync               | AppSync\_API               | Latency                                  |
| AWS     | Athena                     | WorkGroup                  | ProcessedBytes                           |
| Azure   | Data\_Factory              | Factories                  | ActivityFailedRuns                       |
| Azure   | Data\_Factory              | Factories                  | ActivitySucceededRuns                    |
| Azure   | Data\_Factory              | Factories                  | IntegrationRuntimeAvailableMemory        |
| Azure   | Data\_Factory              | Factories                  | IntegrationRuntimeCpuPercentage          |
| Azure   | Data\_Factory              | Factories                  | PipelineFailedRuns                       |
| Azure   | Data\_Factory              | Factories                  | PipelineSucceededRuns                    |
| Azure   | Data\_Factory              | Factories                  | TriggerFailedRuns                        |
| Azure   | Data\_Factory              | Factories                  | TriggerSucceededRuns                     |
| Azure   | Event\_Hubs                | Event\_Hub\_Namespaces     | IncomingBytes                            |
| Azure   | Event\_Hubs                | Event\_Hub\_Namespaces     | OutgoingBytes                            |
| Azure   | Event\_Hubs                | Event\_Hub\_Namespaces     | IncomingMessages                         |
| Azure   | Event\_Hubs                | Event\_Hub\_Namespaces     | OutgoingMessages                         |
| Azure   | Event\_Hubs                | Event\_Hub\_Namespaces     | SuccessfulRequests                       |
| Azure   | Event\_Hubs                | Event\_Hub\_Namespaces     | ThrottledRequests                        |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | OrchestrationActivityRunsEnded           |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | OrchestrationPipelineRunsEnded           |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | OrchestrationTriggersEnded               |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | SQLOnDemandLoginAttempts                 |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | SQLOnDemandQueriesEnded                  |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | SQLOnDemandQueryProcessedBytes           |
| Azure   | Log\_Analytics\_Workspaces | Workspaces                 | Average\_Total Bytes Received            |
| Azure   | Log\_Analytics\_Workspaces | Workspaces                 | Average\_Free Physical Memory            |
| Azure   | Log\_Analytics\_Workspaces | Workspaces                 | Average\_Uptime                          |
| Azure   | Log\_Analytics\_Workspaces | Workspaces                 | Heartbeat                                |
| Azure   | Log\_Analytics\_Workspaces | Workspaces                 | Average\_Used Memory Mbytes              |
| Azure   | Log\_Analytics\_Workspaces | Workspaces                 | Average\_Used Memory kBytes              |
| AWS     | Elasticsearch\_Service     | Domain                     | ClusterStatus.green                      |
| AWS     | Elasticsearch\_Service     | Domain                     | DiskQueueDepth                           |
| AWS     | Elasticsearch\_Service     | Domain                     | Nodes                                    |
| AWS     | Elasticsearch\_Service     | Domain                     | ReadIOPS                                 |
| AWS     | Elasticsearch\_Service     | Domain                     | WriteIOPS                                |
| AWS     | Elasticsearch\_Service     | Domain                     | ReadLatency                              |
| AWS     | Kinesis                    | Stream                     | GetRecords.Bytes                         |
| AWS     | Kinesis                    | Stream                     | GetRecords.IteratorAge                   |
| AWS     | Kinesis                    | Stream                     | GetRecords.Records                       |
| AWS     | Kinesis                    | Stream                     | IncomingBytes                            |
| AWS     | Kinesis                    | Stream                     | IncomingRecords                          |
| AWS     | Kinesis                    | Stream                     | PutRecords.Bytes                         |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | BuiltinSqlPoolDataProcessedBytes         |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | BuiltinSqlPoolLoginAttempts              |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | IntegrationActivityRunsEnded             |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | IntegrationPipelineRunsEnded             |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_Analytics  | IntegrationTriggerRunsEnded              |
| Azure   | Data\_Factory              | Factories                  | ActivityCancelledRuns                    |
| Azure   | Data\_Factory              | Factories                  | FactorySizeInGbUnits                     |
| Azure   | Data\_Factory              | Factories                  | IntegrationRuntimeAvailableNodeNumber    |
| Azure   | Data\_Factory              | Factories                  | IntegrationRuntimeAverageTaskPickupDelay |
| Azure   | Data\_Factory              | Factories                  | IntegrationRuntimeQueueLength            |
| Azure   | Data\_Factory              | Factories                  | MaxAllowedFactorySizeInGbUnits           |
| Azure   | Data\_Factory              | Factories                  | MaxAllowedResourceCount                  |
| Azure   | Data\_Factory              | Factories                  | PipelineCancelledRuns                    |
| Azure   | Data\_Factory              | Factories                  | TriggerCancelledRuns                     |
| Azure   | Data\_Factory              | Factories                  | ResourceCount                            |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_SQL\_Pools | CPUPercent                               |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_SQL\_Pools | DWUUsedPercent                           |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_SQL\_Pools | MemoryUsedPercent                        |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_SQL\_Pools | CPU                                      |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_SQL\_Pools | EventsProcessed                          |
| Azure   | Azure\_Synapse\_Analytics  | Azure\_Synapse\_SQL\_Pools | BigDataPoolApplicationsActive            |
| AWS     | EMR                        | Clusters                   | AppsCompleted                            |
| Azure   | Azure\_HDInsight           | Cluster                    | NumActiveWorkers                         |
| Azure   | Azure\_HDInsight           | Cluster                    | GatewayRequests                          |
| AWS     | EMR                        | Clusters                   | JobsFailed                               |
| AWS     | EMR                        | Clusters                   | AppsFailed                               |
| AWS     | EMR                        | Clusters                   | HbaseBackupFailed                        |

# Application Integration

| Service | Resource Type | Resource | Metric                                |
| ------- | ------------- | -------- | ------------------------------------- |
| AWS     | SQS           | Queues   | ApproximateAgeOfOldestMessage         |
| AWS     | SQS           | Queues   | ApproximateNumberOfMessagesDelayed    |
| AWS     | SQS           | Queues   | NumberOfEmptyReceives                 |
| AWS     | SNS           | Topics   | NumberOfMessagesPublished             |
| AWS     | SNS           | Topics   | NumberOfNotificationsDelivered        |
| AWS     | SNS           | Topics   | NumberOfNotificationsFailed           |
| AWS     | SNS           | Topics   | PublishSize                           |
| AWS     | SNS           | Topics   | SMSSuccessRate                        |
| AWS     | Amazon\_MQ    | Broker   | CpuUtilization                        |
| AWS     | Amazon\_MQ    | Broker   | NetworkIn                             |
| AWS     | Amazon\_MQ    | Broker   | NetworkOut                            |
| AWS     | Amazon\_MQ    | Broker   | HeapUsage                             |
| AWS     | Amazon\_MQ    | Broker   | TotalConsumerCount                    |
| AWS     | Amazon\_MQ    | Broker   | TotalMessageCount                     |
| AWS     | Amazon\_MQ    | Broker   | TotalProducerCount                    |
| AWS     | Amazon\_MQ    | Broker   | StorePercentUsage                     |
| AWS     | Amazon\_MQ    | Broker   | TempPercentUsage                      |
| AWS     | Amazon\_MQ    | Broker   | CpuCreditBalance                      |
| AWS     | Amazon\_MQ    | Broker   | InFlightCount                         |
| AWS     | SQS           | Queues   | ApproximateNumberOfMessagesNotVisible |
| AWS     | SQS           | Queues   | ApproximateNumberOfMessagesVisible    |
| AWS     | SQS           | Queues   | NumberOfMessagesDeleted               |
| AWS     | SQS           | Queues   | NumberOfMessagesReceived              |
| AWS     | SQS           | Queues   | NumberOfMessagesSent                  |
| AWS     | SQS           | Queues   | SentMessageSize                       |

# Big Data

| Service | Resource Type | Resource        | Metric                                                                      |
| ------- | ------------- | --------------- | --------------------------------------------------------------------------- |
| GCP     | Big\_Query    | Data\_Transfers | bigquerydatatransfer.googleapis.com/transfer\_config/active\_runs           |
| GCP     | Big\_Query    | Data\_Transfers | bigquerydatatransfer.googleapis.com/transfer\_config/completed\_runs        |
| GCP     | Big\_Query    | Data\_Transfers | bigquerydatatransfer.googleapis.com/transfer\_config/run\_duration\_seconds |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/storage/uploaded\_bytes                             |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/slots/allocated                                     |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/job/num\_in\_flight                                 |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/query/execution\_times                              |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/query/statement\_scanned\_bytes                     |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/storage/stored\_bytes                               |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/storage/table\_count                                |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/slots/total\_allocated\_for\_reservation            |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/query/count                                         |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/storage/uploaded\_bytes\_billed                     |
| GCP     | Big\_Query    | Datasets        | bigquery.googleapis.com/storage/uploaded\_row\_count                        |
| GCP     | Big\_Query    | Datasets        | bigquerybiengine.googleapis.com/model/request\_count                        |
| GCP     | Big\_Query    | Datasets        | bigquerybiengine.googleapis.com/model/inflight\_requests                    |
| GCP     | Big\_Query    | Datasets        | bigquerybiengine.googleapis.com/model/request\_latencies                    |
| GCP     | Big\_Query    | Datasets        | bigquerybiengine.googleapis.com/reservation/total\_bytes                    |
| GCP     | Big\_Query    | Datasets        | bigquerybiengine.googleapis.com/reservation/used\_bytes                     |

# Compute

| Service | Resource Type      | Resource                      | Metric                                                                    |
| ------- | ------------------ | ----------------------------- | ------------------------------------------------------------------------- |
| AWS     | EC2                | Spot\_Fleet\_Requests         | AvailableInstancePoolsCount                                               |
| AWS     | EC2                | Spot\_Fleet\_Requests         | BidsSubmittedForCapacity                                                  |
| AWS     | EC2                | Spot\_Fleet\_Requests         | EligibleInstancePoolCount                                                 |
| AWS     | EC2                | Spot\_Fleet\_Requests         | FulfilledCapacity                                                         |
| AWS     | EC2                | Spot\_Fleet\_Requests         | MaxPercentCapacityAllocation                                              |
| AWS     | EC2                | Spot\_Fleet\_Requests         | PendingCapacity                                                           |
| AWS     | EC2                | Spot\_Fleet\_Requests         | PercentCapacityAllocation                                                 |
| AWS     | EC2                | Spot\_Fleet\_Requests         | TargetCapacity                                                            |
| AWS     | EC2                | Spot\_Fleet\_Requests         | TerminatingCapacity                                                       |
| AWS     | EC2                | Classic\_Load\_Balancers      | HealthyHostCount                                                          |
| AWS     | EC2                | Classic\_Load\_Balancers      | UnHealthyHostCount                                                        |
| AWS     | EC2                | Classic\_Load\_Balancers      | BackendConnectionErrors                                                   |
| AWS     | EC2                | Classic\_Load\_Balancers      | HTTPCode\_ELB\_4XX                                                        |
| AWS     | EC2                | Classic\_Load\_Balancers      | RequestCount                                                              |
| AWS     | EC2                | Classic\_Load\_Balancers      | SpilloverCount                                                            |
| AWS     | EC2                | Classic\_Load\_Balancers      | SurgeQueueLength                                                          |
| AWS     | EC2                | Classic\_Load\_Balancers      | Latency                                                                   |
| AWS     | EC2                | Classic\_Load\_Balancers      | HTTPCode\_ELB\_5XX                                                        |
| AWS     | EC2                | Instances                     | CPUUtilization                                                            |
| AWS     | EC2                | Instances                     | DiskReadOps                                                               |
| AWS     | EC2                | Instances                     | DiskWriteOps                                                              |
| AWS     | EC2                | Instances                     | NetworkIn                                                                 |
| AWS     | EC2                | Instances                     | NetworkOut                                                                |
| AWS     | EC2                | Instances                     | CPUCreditUsage                                                            |
| AWS     | EC2                | Instances                     | CPUCreditBalance                                                          |
| AWS     | EC2                | Instances                     | CPUSurplusCreditBalance                                                   |
| AWS     | EC2                | Instances                     | CPUSurplusCreditsCharged                                                  |
| AWS     | EC2                | Instances                     | StatusCheckFailed                                                         |
| AWS     | EC2                | Instances                     | StatusCheckFailed\_Instance                                               |
| AWS     | EC2                | Instances                     | StatusCheckFailed\_System                                                 |
| AWS     | EC2                | Load\_Balancers               | HealthyHostCount                                                          |
| AWS     | EC2                | Load\_Balancers               | UnHealthyHostCount                                                        |
| AWS     | EC2                | Load\_Balancers               | ClientTLSNegotiationErrorCount                                            |
| AWS     | EC2                | Load\_Balancers               | RejectedConnectionCount                                                   |
| AWS     | EC2                | Load\_Balancers               | TargetConnectionErrorCount                                                |
| AWS     | EC2                | Load\_Balancers               | HTTPCode\_Target\_5XX\_Count                                              |
| AWS     | EC2                | Load\_Balancers               | HTTPCode\_ELB\_5XX\_Count                                                 |
| AWS     | EC2                | Load\_Balancers               | ConsumedLCUs                                                              |
| AWS     | EC2                | Load\_Balancers               | ProcessedBytes                                                            |
| AWS     | EC2                | Load\_Balancers               | HTTPCode\_Target\_4XX\_Count                                              |
| AWS     | Elastic\_Beanstalk | Environment                   | EnvironmentHealth                                                         |
| AWS     | Lambda             | Functions                     | Invocations                                                               |
| AWS     | Lambda             | Functions                     | Errors                                                                    |
| AWS     | Lambda             | Functions                     | Throttles                                                                 |
| AWS     | Lambda             | Functions                     | Duration                                                                  |
| AWS     | Lambda             | Functions                     | ConcurrentExecutions                                                      |
| AWS     | EKS                | Kubernetes\_Cluster           | pod\_cpu\_utilization                                                     |
| AWS     | EKS                | Kubernetes\_Cluster           | node\_cpu\_utilization                                                    |
| AWS     | EKS                | Kubernetes\_Cluster           | pod\_memory\_utilization                                                  |
| AWS     | EKS                | Kubernetes\_Cluster           | node\_memory\_utilization                                                 |
| AWS     | EKS                | Kubernetes\_Cluster           | pod\_cpu\_reserved\_capacity                                              |
| AWS     | EKS                | Kubernetes\_Cluster           | node\_cpu\_reserved\_capacity                                             |
| AWS     | EKS                | Kubernetes\_Cluster           | pod\_memory\_reserved\_capacity                                           |
| AWS     | EKS                | Kubernetes\_Cluster           | node\_memory\_reserved\_capacity                                          |
| AWS     | EKS                | Kubernetes\_Cluster           | pod\_network\_tx\_bytes                                                   |
| AWS     | EKS                | Kubernetes\_Cluster           | pod\_network\_rx\_bytes                                                   |
| AWS     | EKS                | Kubernetes\_Cluster           | cluster\_node\_count                                                      |
| AWS     | EKS                | Kubernetes\_Cluster           | cluster\_failed\_node\_count                                              |
| AWS     | EKS                | Kubernetes\_Cluster           | node\_cpu\_limit                                                          |
| AWS     | EKS                | Kubernetes\_Cluster           | pod\_cpu\_utilization\_over\_pod\_limit                                   |
| AWS     | EKS                | Kubernetes\_Cluster           | node\_memory\_limit                                                       |
| AWS     | EKS                | Kubernetes\_Cluster           | pod\_memory\_utilization\_over\_pod\_limit                                |
| Azure   | Virtual\_Machines  | Virtual\_Machine\_Scale\_Sets | CPU Credits Consumed                                                      |
| Azure   | Virtual\_Machines  | Virtual\_Machine\_Scale\_Sets | CPU Credits Remaining                                                     |
| Azure   | Virtual\_Machines  | Virtual\_Machine\_Scale\_Sets | Disk Read Operations/Sec                                                  |
| Azure   | Virtual\_Machines  | Virtual\_Machine\_Scale\_Sets | Disk Write Operations/Sec                                                 |
| Azure   | Virtual\_Machines  | Virtual\_Machine\_Scale\_Sets | Network In                                                                |
| Azure   | Virtual\_Machines  | Virtual\_Machine\_Scale\_Sets | Network Out                                                               |
| Azure   | Virtual\_Machines  | Virtual\_Machine\_Scale\_Sets | Percentage CPU                                                            |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | CPU Credits Consumed                                                      |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | CPU Credits Remaining                                                     |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Disk Read Operations/Sec                                                  |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Disk Write Operations/Sec                                                 |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Network In                                                                |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Network Out                                                               |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Percentage CPU                                                            |
| GCP     | Compute\_Engine    | VM\_Instances                 | utilization                                                               |
| GCP     | Compute\_Engine    | VM\_Instances                 | usage\_time                                                               |
| GCP     | Compute\_Engine    | VM\_Instances                 | read\_bytes\_count                                                        |
| GCP     | Compute\_Engine    | VM\_Instances                 | write\_bytes\_count                                                       |
| GCP     | Compute\_Engine    | VM\_Instances                 | received\_bytes\_count                                                    |
| GCP     | Compute\_Engine    | VM\_Instances                 | sent\_bytes\_count                                                        |
| GCP     | Compute\_Engine    | Disks                         | byte\_count                                                               |
| GCP     | Compute\_Engine    | Disks                         | excluded\_log\_entry\_count                                               |
| GCP     | Compute\_Engine    | Disks                         | log\_entry\_count                                                         |
| GCP     | Compute\_Engine    | Instance\_Groups              | predicted\_capacity                                                       |
| GCP     | Compute\_Engine    | Instance\_Groups              | predicted\_size                                                           |
| GCP     | Compute\_Engine    | Instance\_Groups              | predicted\_utilization                                                    |
| GCP     | Compute\_Engine    | Network\_Endpoint\_Group      | byte\_count                                                               |
| GCP     | Compute\_Engine    | Network\_Endpoint\_Group      | excluded\_log\_entry\_count                                               |
| GCP     | Compute\_Engine    | Network\_Endpoint\_Group      | log\_entry\_count                                                         |
| GCP     | Compute\_Engine    | VM\_Instances                 | usage\_time                                                               |
| GCP     | Compute\_Engine    | VM\_Instances                 | utilization                                                               |
| GCP     | Compute\_Engine    | VM\_Instances                 | read\_bytes\_count                                                        |
| GCP     | Compute\_Engine    | VM\_Instances                 | write\_bytes\_count                                                       |
| GCP     | Compute\_Engine    | VM\_Instances                 | received\_bytes\_count                                                    |
| GCP     | Compute\_Engine    | VM\_Instances                 | sent\_bytes\_count                                                        |
| AWS     | EC2                | Spot\_Fleet\_Requests         | EBSByteBalance%                                                           |
| AWS     | EC2                | Spot\_Fleet\_Requests         | EBSIOBalance%                                                             |
| AWS     | Elastic\_Beanstalk | Environment                   | EnvironmentHealth                                                         |
| AWS     | Lambda             | Functions                     | DeadLetterErrors                                                          |
| AWS     | Lambda             | Functions                     | IteratorAge                                                               |
| AWS     | Lambda             | Functions                     | DestinationDeliveryFailures                                               |
| AWS     | Lambda             | Functions                     | ProvisionedConcurrencyInvocations                                         |
| AWS     | Lambda             | Functions                     | ProvisionedConcurrentExecutions                                           |
| AWS     | Lambda             | Functions                     | UnreservedConcurrentExecutions                                            |
| AWS     | Lightsail          | Lightsail\_Databases          | CPUUtilization                                                            |
| AWS     | Lightsail          | Lightsail\_Databases          | DatabaseConnections                                                       |
| AWS     | Lightsail          | Lightsail\_Databases          | DiskQueueDepth                                                            |
| AWS     | Lightsail          | Lightsail\_Databases          | NetworkReceiveThroughput                                                  |
| AWS     | Lightsail          | Lightsail\_Databases          | NetworkTransmitThroughput                                                 |
| AWS     | Lightsail          | Lightsail\_Instances          | CPUUtilization                                                            |
| AWS     | Lightsail          | Lightsail\_Instances          | NetworkIn                                                                 |
| AWS     | Lightsail          | Lightsail\_Instances          | NetworkOut                                                                |
| AWS     | Lightsail          | Lightsail\_Instances          | StatusCheckFailed                                                         |
| AWS     | Lightsail          | Lightsail\_Instances          | StatusCheckFailed\_Instance                                               |
| AWS     | Lightsail          | Lightsail\_Instances          | StatusCheckFailed\_System                                                 |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Available Memory Bytes                                                    |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Data Disk Queue Depth                                                     |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Data Disk Read Bytes/sec                                                  |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Data Disk Read Operations/Sec                                             |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Data Disk Write Bytes/sec                                                 |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Data Disk Write Operations/Sec                                            |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Disk Read Bytes                                                           |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Disk Write Bytes                                                          |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Inbound Flows                                                             |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Inbound Flows Maximum Creation Rate                                       |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Network In Total                                                          |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Network Out Total                                                         |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | OS Disk Queue Depth                                                       |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | OS Disk Read Bytes/sec                                                    |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | OS Disk Read Operations/Sec                                               |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | OS Disk Write Bytes/sec                                                   |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | OS Disk Write Operations/Sec                                              |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Outbound Flows                                                            |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Outbound Flows Maximum Creation Rate                                      |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Premium Data Disk Cache Read Hit                                          |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Premium OS Disk Cache Read Hit                                            |
| Azure   | Virtual\_Machines  | Virtual\_Machines             | Premium OS Disk Cache Read Miss                                           |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/read\_ops\_count                     |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/read\_bytes\_count                   |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/write\_ops\_count                    |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/write\_bytes\_count                  |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/throttled\_write\_ops\_count         |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/throttled\_write\_bytes\_count       |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/read\_bytes\_count                   |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/max\_write\_ops\_count               |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/max\_read\_bytes\_count              |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/max\_read\_ops\_count                |
| GCP     | Compute\_Engine    | Disks                         | compute.googleapis.com/instance/disk/max\_write\_bytes\_count             |
| AWS     | EKS                | Kubernetes\_Cluster           | node\_cpu\_usage\_total                                                   |
| AWS     | EKS                | Kubernetes\_Cluster           | node\_number\_of\_running\_pods                                           |
| GCP     | Compute\_Engine    | VM\_Instances                 | agent.googleapis.com/memory/percent\_used                                 |
| GCP     | Compute\_Engine    | VM\_Instances                 | compute.googleapis.com/instance/uptime                                    |
| GCP     | Compute\_Engine    | VM\_Instances                 | compute.googleapis.com/guest/system/uptime                                |
| GCP     | Compute\_Engine    | VM\_Instances                 | compute.googleapis.com/instance/integrity/early\_boot\_validation\_status |
| GCP     | Compute\_Engine    | VM\_Instances                 | compute.googleapis.com/instance/integrity/late\_boot\_validation\_status  |
| GCP     | Kubernetes\_Engine | Clusters                      | kubernetes.io/container/cpu/limit\_utilization                            |
| GCP     | Kubernetes\_Engine | Clusters                      | kubernetes.io/container/memory/limit\_utilization                         |
| GCP     | Kubernetes\_Engine | Clusters                      | kubernetes.io/container/uptime                                            |
| GCP     | Kubernetes\_Engine | Clusters                      | kubernetes.io/container/memory/request\_utilization                       |
| GCP     | Kubernetes\_Engine | Clusters                      | kubernetes.io/container/restart\_count                                    |
| GCP     | Kubernetes\_Engine | Clusters                      | kubernetes.io/node/memory/allocatable\_utilization                        |
| GCP     | Kubernetes\_Engine | Clusters                      | kubernetes.io/pod/volume/utilization                                      |
| AWS     | EC2                | Spot\_Fleet\_Requests         | EBSByteBalance%                                                           |
| AWS     | EC2                | Spot\_Fleet\_Requests         | EBSIOBalance%                                                             |
| OCI     | Compute            | Instance\_Pools               | CpuUtilization                                                            |
| OCI     | Compute            | Instance\_Pools               | MemoryUtilization                                                         |
| OCI     | Compute            | Instance\_Pools               | DiskIopsRead                                                              |
| OCI     | Compute            | Instance\_Pools               | DiskIopsWritten                                                           |
| AWS     | EC2                | Host                          | DedicatedHostCPUUtilization                                               |
| AWS     | Elastic\_Beanstalk | Environment                   | Status5xx                                                                 |
| GCP     | Compute\_Engine    | Regional\_Disks               | compute.googleapis.com/instance/disk/read\_ops\_count                     |
| GCP     | Compute\_Engine    | Regional\_Disks               | compute.googleapis.com/instance/disk/write\_ops\_count                    |
| GCP     | App\_Engine        | Versions                      | appengine.googleapis.com/system/cpu/utilization                           |
| GCP     | App\_Engine        | Versions                      | appengine.googleapis.com/system/memory/usage                              |
| GCP     | App\_Engine        | Versions                      | appengine.googleapis.com/flex/cpu/utilization                             |
| GCP     | App\_Engine        | Versions                      | appengine.googleapis.com/flex/memory/usage                                |
| GCP     | App\_Engine        | Versions                      | appengine.googleapis.com/flex/connections/current                         |
| GCP     | App\_Engine        | App\_Services\_Instances      | appengine.googleapis.com/flex/instance/cpu/utilization                    |
| GCP     | App\_Engine        | App\_Services\_Instances      | appengine.googleapis.com/flex/instance/guest/memory/bytes\_used           |
| GCP     | App\_Engine        | App\_Services\_Instances      | appengine.googleapis.com/flex/instance/nginx/connections/current          |
| GCP     | App\_Engine        | App\_Services\_Instances      | appengine.googleapis.com/flex/instance/guest/disk/bytes\_used             |

# Container

| Service | Resource Type              | Resource          | Metric                                         |
| ------- | -------------------------- | ----------------- | ---------------------------------------------- |
| AWS     | ECS                        | Cluster           | CPUUtilization                                 |
| AWS     | ECS                        | Cluster           | MemoryUtilization                              |
| Azure   | Container\_Registry        | Registry          | AgentPoolCPUTime                               |
| Azure   | Container\_Registry        | Registry          | RunDuration                                    |
| Azure   | Container\_Registry        | Registry          | SuccessfulPullCount                            |
| Azure   | Container\_Registry        | Registry          | SuccessfulPushCount                            |
| Azure   | Container\_Registry        | Registry          | TotalPullCount                                 |
| Azure   | Container\_Registry        | Registry          | TotalPushCount                                 |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | apiserver\_current\_inflight\_requests         |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | kube\_node\_status\_allocatable\_cpu\_cores    |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | kube\_node\_status\_allocatable\_memory\_bytes |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | kube\_node\_status\_condition                  |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | node\_cpu\_usage\_percentage                   |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | node\_disk\_usage\_bytes                       |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | node\_disk\_usage\_percentage                  |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | node\_network\_in\_bytes                       |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | node\_network\_out\_bytes                      |
| AWS     | ECS                        | Cluster           | GPUReservation                                 |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | kube\_pod\_status\_phase                       |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | kube\_pod\_status\_ready                       |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | node\_network\_out\_bytes                      |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | node\_network\_in\_bytes                       |
| Azure   | Azure\_Kubernetes\_Service | Cluster           | node\_cpu\_usage\_percentage                   |
| Azure   | Container\_Instances       | Container\_Groups | CpuUsage                                       |
| Azure   | Container\_Instances       | Container\_Groups | MemoryUsage                                    |
| Azure   | Azure\_Kubernetes\_Service | Agent\_Pools      | node\_cpu\_usage\_percentage                   |
| Azure   | Azure\_Kubernetes\_Service | Agent\_Pools      | node\_network\_in\_bytes                       |
| Azure   | Azure\_Kubernetes\_Service | Agent\_Pools      | node\_network\_out\_bytes                      |

# Content Delivery

| Service | Resource Type | Resource           | Metric         |
| ------- | ------------- | ------------------ | -------------- |
| AWS     | CloudFront    | Web\_Distributions | 4xxErrorRate   |
| AWS     | CloudFront    | Web\_Distributions | CacheHitRate   |
| AWS     | CloudFront    | Web\_Distributions | OriginLatency  |
| AWS     | CloudFront    | Web\_Distributions | 5xxErrorRate   |
| AWS     | CloudFront    | Web\_Distributions | Requests       |
| AWS     | CloudFront    | Web\_Distributions | TotalErrorRate |

# Databases

| Service | Resource Type                 | Resource                | Metric                                                         |
| ------- | ----------------------------- | ----------------------- | -------------------------------------------------------------- |
| AWS     | DynamoDB                      | Table                   | ProvisionedReadCapacityUnits                                   |
| AWS     | DynamoDB                      | Table                   | ConsumedWriteCapacityUnits                                     |
| AWS     | DynamoDB                      | Table                   | ProvisionedWriteCapacityUnits                                  |
| AWS     | DynamoDB                      | Table                   | ConsumedReadCapacityUnits                                      |
| AWS     | DynamoDB                      | Table                   | ReadThrottleEvents                                             |
| AWS     | DynamoDB                      | Table                   | WriteThrottleEvents                                            |
| AWS     | DynamoDB                      | Table                   | SystemErrors                                                   |
| AWS     | RDS                           | Databases               | FreeableMemory                                                 |
| AWS     | RDS                           | Databases               | FreeStorageSpace                                               |
| AWS     | RDS                           | Databases               | ReadIOPS                                                       |
| AWS     | RDS                           | Databases               | CPUUtilization                                                 |
| AWS     | RDS                           | Databases               | DatabaseConnection                                             |
| AWS     | RDS                           | Databases               | WriteIOPS                                                      |
| AWS     | RDS                           | Databases               | DiskQueueDepth                                                 |
| AWS     | RDS                           | Databases               | ReadLatency                                                    |
| AWS     | RDS                           | Databases               | WriteLatency                                                   |
| AWS     | RDS                           | Databases               | SwapUsage                                                      |
| AWS     | Amazon\_QLDB                  | Ledger                  | JournalStorage                                                 |
| AWS     | Amazon\_QLDB                  | Ledger                  | IndexedStorage                                                 |
| AWS     | Amazon\_QLDB                  | Ledger                  | ReadIOs                                                        |
| AWS     | Amazon\_QLDB                  | Ledger                  | WriteIOs                                                       |
| AWS     | Amazon\_QLDB                  | Ledger                  | OccConflictExceptions                                          |
| Azure   | Azure\_Cache\_Redis           | Redis                   | percentProcessorTime                                           |
| Azure   | Azure\_Cache\_Redis           | Redis                   | cachehits                                                      |
| Azure   | Azure\_Cache\_Redis           | Redis                   | cachemisses                                                    |
| Azure   | Azure\_Cache\_Redis           | Redis                   | cacheRead                                                      |
| Azure   | Azure\_Cache\_Redis           | Redis                   | cacheWrite                                                     |
| Azure   | Azure\_Cache\_Redis           | Redis                   | operationsPerSecond                                            |
| Azure   | Azure\_Cache\_Redis           | Redis                   | totalcommandsprocessed                                         |
| Azure   | Azure\_Cache\_Redis           | Redis                   | usedmemory                                                     |
| Azure   | Azure\_Cache\_Redis           | Redis                   | usedmemorypercentage                                           |
| Azure   | Azure\_Cache\_Redis           | Redis                   | cacheLatency                                                   |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | AvailableStorage                                               |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | DataUsage                                                      |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | TotalRequests                                                  |
| Azure   | Azure\_SQL\_Managed\_Instance | SQL\_Managed\_Instances | avg\_cpu\_percent                                              |
| Azure   | Azure\_SQL\_Managed\_Instance | SQL\_Managed\_Instances | io\_bytes\_read                                                |
| Azure   | Azure\_SQL\_Managed\_Instance | SQL\_Managed\_Instances | io\_bytes\_written                                             |
| Azure   | Azure\_SQL\_Managed\_Instance | SQL\_Managed\_Instances | io\_requests                                                   |
| Azure   | Azure\_SQL\_Managed\_Instance | SQL\_Managed\_Instances | reserved\_storage\_mb                                          |
| Azure   | Azure\_SQL\_Managed\_Instance | SQL\_Managed\_Instances | storage\_space\_used\_mb                                       |
| Azure   | Azure\_SQL\_Managed\_Instance | SQL\_Managed\_Instances | virtual\_core\_count                                           |
| Azure   | Servers                       | PGSQL                   | cpu\_percent                                                   |
| Azure   | Servers                       | PGSQL                   | io\_consumption\_percent                                       |
| Azure   | Servers                       | PGSQL                   | memory\_percent                                                |
| Azure   | Servers                       | PGSQL                   | storage\_percent                                               |
| Azure   | Servers                       | MySQL                   | cpu\_percent                                                   |
| Azure   | Servers                       | MySQL                   | io\_consumption\_percent                                       |
| Azure   | Servers                       | MySQL                   | memory\_percent                                                |
| Azure   | Servers                       | MySQL                   | storage\_percent                                               |
| Azure   | Servers                       | MSSQL                   | connection\_failed                                             |
| Azure   | Servers                       | MSSQL                   | deadlock                                                       |
| Azure   | Servers                       | MSSQL                   | dtu\_consumption\_percent                                      |
| Azure   | Servers                       | Databases               | connection\_failed                                             |
| Azure   | Servers                       | Databases               | cpu\_percent                                                   |
| Azure   | Servers                       | Databases               | deadlock                                                       |
| Azure   | Servers                       | Databases               | dtu\_consumption\_percent                                      |
| Azure   | Servers                       | Databases               | storage\_percent                                               |
| GCP     | Bigtable                      | Bigtable\_Instances     | cpu\_load                                                      |
| GCP     | Bigtable                      | Bigtable\_Instances     | disk\_load                                                     |
| GCP     | Bigtable                      | Bigtable\_Instances     | storage\_utilization                                           |
| GCP     | Bigtable                      | Bigtable\_Instances     | bytes\_used                                                    |
| GCP     | FileStore                     | Cloud\_FileStore        | free\_bytes                                                    |
| GCP     | FileStore                     | Cloud\_FileStore        | free\_bytes\_percent                                           |
| GCP     | FileStore                     | Cloud\_FileStore        | read\_bytes\_count                                             |
| GCP     | FileStore                     | Cloud\_FileStore        | read\_ops\_count                                               |
| GCP     | FileStore                     | Cloud\_FileStore        | used\_bytes                                                    |
| GCP     | FileStore                     | Cloud\_FileStore        | write\_bytes\_count                                            |
| GCP     | SQL                           | SQL\_Instances          | utilization                                                    |
| GCP     | SQL                           | SQL\_Instances          | utilization                                                    |
| GCP     | SQL                           | SQL\_Instances          | utilization                                                    |
| GCP     | SQL                           | SQL\_Instances          | queries                                                        |
| GCP     | SQL                           | SQL\_Instances          | connections                                                    |
| GCP     | Spanner                       | Spanner\_Instances      | received\_bytes\_count                                         |
| GCP     | Spanner                       | Spanner\_Instances      | request\_count                                                 |
| GCP     | Spanner                       | Spanner\_Instances      | sent\_bytes\_count                                             |
| GCP     | Spanner                       | Spanner\_Instances      | used\_bytes                                                    |
| GCP     | Spanner                       | Spanner\_Instances      | utilization                                                    |
| AWS     | Redshift                      | Redshift\_Clusters      | WriteIOPS                                                      |
| AWS     | Redshift                      | Redshift\_Clusters      | ReadIOPS                                                       |
| AWS     | Redshift                      | Redshift\_Usage\_Limits | N                                                              |
| AWS     | Redshift                      | Cluster\_SecurityGroups | N                                                              |
| AWS     | RDS                           | DB\_Cluster             | CPUUtilization                                                 |
| AWS     | RDS                           | DB\_Cluster             | ReadLatency                                                    |
| AWS     | RDS                           | DB\_Cluster             | WriteLatency                                                   |
| AWS     | RDS                           | DB\_Cluster             | LoginFailures                                                  |
| AWS     | RDS                           | DB\_Cluster             | AuroraVolumeBytesLeftTotal                                     |
| AWS     | RDS                           | DB\_Cluster             | Queries                                                        |
| AWS     | RDS                           | DB\_Cluster             | FreeLocalStorage                                               |
| AWS     | RDS                           | DB\_Cluster             | DatabaseConnections                                            |
| AWS     | RDS                           | DB\_Cluster             | EBSByteBalance%                                                |
| AWS     | RDS                           | DB\_Cluster             | EBSIOBalance%                                                  |
| AWS     | RDS                           | DB\_Cluster             | EngineUptime                                                   |
| AWS     | RDS                           | DB\_Cluster             | NetworkThroughput                                              |
| AWS     | RDS                           | DB\_Cluster             | NetworkTransmitThroughput                                      |
| AWS     | RDS                           | DB\_Cluster             | VolumeBytesUsed                                                |
| AWS     | RDS                           | DB\_Cluster             | VolumeWriteIOPs                                                |
| AWS     | Redshift                      | Redshift\_Clusters      | NetworkReceiveThroughput                                       |
| AWS     | Redshift                      | Redshift\_Clusters      | NetworkTransmitThroughput                                      |
| AWS     | Redshift                      | Redshift\_Clusters      | TotalTableCount                                                |
| Azure   | Servers                       | PGSQL                   | active\_connections                                            |
| Azure   | Servers                       | PGSQL                   | backup\_storage\_used                                          |
| Azure   | Servers                       | PGSQL                   | network\_bytes\_egress                                         |
| Azure   | Servers                       | PGSQL                   | network\_bytes\_ingress                                        |
| Azure   | Servers                       | PGSQL                   | pg\_replica\_log\_delay\_in\_bytes                             |
| Azure   | Servers                       | PGSQL                   | pg\_replica\_log\_delay\_in\_seconds                           |
| Azure   | Servers                       | PGSQL                   | serverlog\_storage\_limit                                      |
| Azure   | Servers                       | PGSQL                   | serverlog\_storage\_percent                                    |
| Azure   | Servers                       | PGSQL                   | serverlog\_storage\_usage                                      |
| Azure   | Servers                       | PGSQL                   | storage\_limit                                                 |
| Azure   | Servers                       | PGSQL                   | storage\_used                                                  |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | AutoscaleMaxThroughput                                         |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | TotalRequestUnits                                              |
| Azure   | Servers                       | MSSQL                   | active\_queries                                                |
| Azure   | Servers                       | MSSQL                   | connection\_successful                                         |
| Azure   | Servers                       | MSSQL                   | cpu\_limit                                                     |
| Azure   | Servers                       | MSSQL                   | cpu\_used                                                      |
| Azure   | Servers                       | MSSQL                   | cpu\_percent                                                   |
| Azure   | Servers                       | MSSQL                   | cache\_used\_percent                                           |
| Azure   | Servers                       | MSSQL                   | dwu\_consumption\_percent                                      |
| Azure   | Servers                       | MSSQL                   | dwu\_limit                                                     |
| Azure   | Servers                       | MSSQL                   | dwu\_used                                                      |
| Azure   | Servers                       | MSSQL                   | memory\_usage\_percent                                         |
| Azure   | Servers                       | MSSQL                   | physical\_data\_read\_percent                                  |
| Azure   | Servers                       | MSSQL                   | sessions\_percent                                              |
| Azure   | Servers                       | MSSQL                   | storage\_percent                                               |
| Azure   | Servers                       | MSSQL                   | tempdb\_log\_used\_percent                                     |
| Azure   | Servers                       | MSSQL                   | wlg\_active\_queries                                           |
| Azure   | Servers                       | MSSQL                   | wlg\_active\_queries\_timeouts                                 |
| Azure   | Servers                       | MySQL                   | active\_connections                                            |
| Azure   | Servers                       | MySQL                   | backup\_storage\_used                                          |
| Azure   | Servers                       | MySQL                   | network\_bytes\_egress                                         |
| Azure   | Servers                       | MySQL                   | network\_bytes\_ingress                                        |
| Azure   | Servers                       | MySQL                   | serverlog\_storage\_limit                                      |
| Azure   | Servers                       | MySQL                   | serverlog\_storage\_percent                                    |
| Azure   | Servers                       | MySQL                   | storage\_percent                                               |
| Azure   | Servers                       | MySQL                   | serverlog\_storage\_usage                                      |
| Azure   | Servers                       | MySQL                   | storage\_limit                                                 |
| Azure   | Servers                       | MySQL                   | storage\_used                                                  |
| GCP     | SQL                           | SQL\_Instances          | cloudsql.googleapis.com/database/cpu/usage\_time               |
| GCP     | SQL                           | SQL\_Instances          | cloudsql.googleapis.com/database/disk/bytes\_used              |
| GCP     | SQL                           | SQL\_Instances          | cloudsql.googleapis.com/database/mysql/received\_bytes\_count  |
| GCP     | SQL                           | SQL\_Instances          | cloudsql.googleapis.com/database/mysql/sent\_bytes\_count      |
| AWS     | Redshift                      | Redshift\_Clusters      | WriteIOPS                                                      |
| AWS     | Redshift                      | Redshift\_Clusters      | ReadIOPS                                                       |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | NormalizedRUConsumption                                        |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | DedicatedGatewayAverageCPUUsage                                |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | DedicatedGatewayMaximumCPUUsage                                |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | DedicatedGatewayAverageMemoryUsage                             |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | DedicatedGatewayRequests                                       |
| Azure   | Azure\_Cache\_Redis           | Redis                   | allpercentprocessortime                                        |
| Azure   | Azure\_Cache\_Redis           | Redis                   | allcacheRead                                                   |
| Azure   | Azure\_Cache\_Redis           | Redis                   | allcacheWrite                                                  |
| Azure   | Azure\_Cache\_Redis           | Redis                   | allusedmemorypercentage                                        |
| Azure   | Azure\_Cache\_Redis           | Redis                   | allconnectedclients                                            |
| Azure   | Azure\_Cache\_Redis           | Redis\_Enterprise       | percentProcessorTime                                           |
| Azure   | Azure\_Cache\_Redis           | Redis\_Enterprise       | cacheRead                                                      |
| Azure   | Azure\_Cache\_Redis           | Redis\_Enterprise       | cacheWrite                                                     |
| Azure   | Azure\_Cache\_Redis           | Redis\_Enterprise       | usedmemorypercentage                                           |
| Azure   | Azure\_Cache\_Redis           | Redis\_Enterprise       | connectedclients                                               |
| GCP     | FileStore                     | Cloud\_FileStore        | average\_read\_latency                                         |
| GCP     | FileStore                     | Cloud\_FileStore        | average\_write\_latency                                        |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/commands/calls                            |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/clients/connected                         |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/clients/blocked                           |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/commands/total\_time                      |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/commands/usec\_per\_call                  |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/keyspace/avg\_ttl                         |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/keyspace/keys                             |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/keyspace/keys\_with\_expiration           |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/persistence/rdb/bgsave\_in\_progress      |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/replication/master/slaves/lag             |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/stats/memory/maxmemory                    |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/stats/memory/system\_memory\_usage\_ratio |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/stats/memory/usage                        |
| GCP     | Memory\_Store                 | Redis                   | redis.googleapis.com/stats/memory/usage\_ratio                 |
| GCP     | SQL                           | SQL\_Instances          | cloudsql.googleapis.com/database/instance\_state               |
| GCP     | SQL                           | SQL\_Instances          | cloudsql.googleapis.com/database/replication/state             |
| GCP     | SQL                           | SQL\_Instances          | cloudsql.googleapis.com/database/replication/replica\_lag      |
| GCP     | SQL                           | SQL\_Instances          | cloudsql.googleapis.com/database/uptime                        |
| GCP     | SQL                           | SQL\_Instances          | cloudsql.googleapis.com/database/up                            |
| AWS     | RDS                           | DB\_Cluster             | CPUUtilization                                                 |
| AWS     | RDS                           | DB\_Cluster             | ReadLatency                                                    |
| AWS     | RDS                           | DB\_Cluster             | WriteLatency                                                   |
| AWS     | RDS                           | DB\_Cluster             | LoginFailures                                                  |
| AWS     | RDS                           | DB\_Cluster             | Queries                                                        |
| AWS     | RDS                           | DB\_Cluster             | AuroraVolumeBytesLeftTotal                                     |
| AWS     | RDS                           | DB\_Cluster             | FreeLocalStorage                                               |
| AWS     | RDS                           | DB\_Cluster             | DatabaseConnections                                            |
| Azure   | Servers                       | Elastic\_Pool\_Database | database\_cpu\_percent                                         |
| Azure   | Servers                       | Elastic\_Pool\_Database | database\_dtu\_consumption\_percent                            |
| Azure   | Databases                     | MS-SQL\_DB              | blocked\_by\_firewall                                          |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | ServiceAvailability                                            |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | MetadataRequests                                               |
| Azure   | Cosmos\_DB                    | Database\_Accounts      | ProvisionedThroughput                                          |
| Azure   | Azure\_Cache\_Redis           | Redis                   | errors                                                         |
| GCP     | FileStore                     | Cloud\_FileStore        | file.googleapis.com/nfs/server/used\_bytes\_percent            |
| AWS     | RDS                           | Databases               | AuroraReplicaLag                                               |
| AWS     | DynamoDB                      | Table                   | ThrottledRequests                                              |

# Developer Tools

| Service | Resource Type | Resource | Metric                |
| ------- | ------------- | -------- | --------------------- |
| AWS     | CodeBuild     | Project  | BuildDuration         |
| AWS     | CodeBuild     | Project  | CPUUtilizedPercent    |
| AWS     | CodeBuild     | Project  | MemoryUtilized        |
| AWS     | CodeBuild     | Project  | MemoryUtilizedPercent |
| AWS     | CodeBuild     | Project  | StorageReadBytes      |
| AWS     | CodeBuild     | Project  | StorageWriteBytes     |

# End User Computing

| Service | Resource Type | Resource   | Metric                    |
| ------- | ------------- | ---------- | ------------------------- |
| AWS     | AppStream     | Fleet      | ActualCapacity            |
| AWS     | AppStream     | Fleet      | AvailableCapacity         |
| AWS     | AppStream     | Fleet      | CapacityUtilization       |
| AWS     | AppStream     | Fleet      | DesiredCapacity           |
| AWS     | AppStream     | Fleet      | InUseCapacity             |
| AWS     | AppStream     | Fleet      | PendingCapacity           |
| AWS     | AppStream     | Fleet      | RunningCapacity           |
| AWS     | AppStream     | Fleet      | InsufficientCapacityError |
| AWS     | Workspaces    | Workspaces | Available                 |
| AWS     | Workspaces    | Workspaces | Unhealthy                 |
| AWS     | Workspaces    | Workspaces | ConnectionAttempt         |
| AWS     | Workspaces    | Workspaces | ConnectionSuccess         |
| AWS     | Workspaces    | Workspaces | ConnectionFailure         |
| AWS     | Workspaces    | Workspaces | SessionLaunchTime         |
| AWS     | Workspaces    | Workspaces | InSessionLatency          |
| AWS     | Workspaces    | Workspaces | SessionDisconnect         |
| AWS     | Workspaces    | Workspaces | UserConnected             |
| AWS     | Workspaces    | Workspaces | Stopped                   |
| AWS     | Workspaces    | Workspaces | Maintenance               |

# Governance

| Service | Resource Type | Resource            | Metric                    |
| ------- | ------------- | ------------------- | ------------------------- |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupPendingInstances     |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupTotalInstances       |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupMinSize              |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupStandbyInstances     |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupDesiredCapacity      |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupMaxSize              |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupTerminatingInstances |
| AWS     | Cloudwatch    | Synthetic-Canaries  | SuccessPercent            |
| AWS     | Cloudwatch    | Synthetic-Canaries  | Duration                  |
| AWS     | Cloudwatch    | Synthetic-Canaries  | 2xx                       |
| AWS     | Cloudwatch    | Synthetic-Canaries  | 4xx                       |
| AWS     | Cloudwatch    | Synthetic-Canaries  | 5xx                       |
| AWS     | Cloudwatch    | Synthetic-Canaries  | Failed                    |
| Aws     | AutoScaling   | AutoScaling\_Groups | GroupInServiceInstances   |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupInServiceCapacity    |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupPendingCapacity      |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupStandbyCapacity      |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupTerminatingCapacity  |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupTotalCapacity        |
| AWS     | AutoScaling   | AutoScaling\_Groups | GroupInServiceInstances   |

# Integration

| Service | Resource Type   | Resource                 | Metric                    |
| ------- | --------------- | ------------------------ | ------------------------- |
| Azure   | Service\_Bus    | Service\_Bus\_Namespaces | IncomingMessages          |
| Azure   | Service\_Bus    | Service\_Bus\_Namespaces | OutgoingMessages          |
| Azure   | Service\_Bus    | Service\_Bus\_Namespaces | DeadletteredMessages      |
| Azure   | Service\_Bus    | Service\_Bus\_Namespaces | SuccessfulRequests        |
| Azure   | Service\_Bus    | Service\_Bus\_Namespaces | ThrottledRequests         |
| Azure   | API\_Management | Service\_List            | BackendDuration           |
| Azure   | API\_Management | Service\_List            | Capacity                  |
| Azure   | API\_Management | Service\_List            | Duration                  |
| Azure   | API\_Management | Service\_List            | EventHubSuccessfulEvents  |
| Azure   | API\_Management | Service\_List            | EventHubTotalEvents       |
| Azure   | API\_Management | Service\_List            | EventHubTotalFailedEvents |
| Azure   | API\_Management | Service\_List            | Requests                  |
| Azure   | Service\_bus    | Service\_Bus\_Namespaces | DeadletteredMessages      |
| Azure   | Service\_bus    | Service\_Bus\_Namespaces | IncomingMessages          |
| Azure   | Service\_bus    | Service\_Bus\_Namespaces | OutgoingMessages          |
| Azure   | Service\_bus    | Service\_Bus\_Namespaces | SuccessfulRequests        |
| Azure   | Service\_bus    | Service\_Bus\_Namespaces | ThrottledRequests         |
| Azure   | Logic\_Apps     | Workflows                | ActionsCompleted          |
| Azure   | Logic\_Apps     | Workflows                | ActionsFailed             |
| Azure   | Logic\_Apps     | Workflows                | ActionsStarted            |
| Azure   | Logic\_Apps     | Workflows                | RunsCompleted             |
| Azure   | Logic\_Apps     | Workflows                | RunsFailed                |
| Azure   | Logic\_Apps     | Workflows                | RunsStarted               |
| Azure   | Logic\_Apps     | Workflows                | TriggersCompleted         |
| Azure   | Logic\_Apps     | Workflows                | TriggersFailed            |
| Azure   | Logic\_Apps     | Workflows                | TriggersStarted           |
| Azure   | Logic\_Apps     | Workflows                | RunFailurePercentage      |
| Azure   | Logic\_Apps     | Workflows                | RunLatency                |

# IoT

| Service | Resource Type     | Resource   | Metric                          |
| ------- | ----------------- | ---------- | ------------------------------- |
| Azure   | Machine\_Learning | Workspaces | Active Cores                    |
| Azure   | Machine\_Learning | Workspaces | Active Nodes                    |
| Azure   | Machine\_Learning | Workspaces | Cancelled Runs                  |
| Azure   | Machine\_Learning | Workspaces | Completed Runs                  |
| Azure   | Machine\_Learning | Workspaces | CpuUtilization                  |
| Azure   | Machine\_Learning | Workspaces | GpuUtilization                  |
| Azure   | Machine\_Learning | Workspaces | Quota Utilization Percentage    |
| Azure   | Stream\_Analytics | Jobs       | AMLCalloutFailedRequests        |
| Azure   | Stream\_Analytics | Jobs       | AMLCalloutInputEvents           |
| Azure   | Stream\_Analytics | Jobs       | AMLCalloutRequests              |
| Azure   | Stream\_Analytics | Jobs       | InputEvents                     |
| Azure   | Stream\_Analytics | Jobs       | OutputEvents                    |
| Azure   | Stream\_Analytics | Jobs       | ResourceUtilization             |
| Azure   | IoT\_Hub          | IoT\_Hub   | RoutingDeliveries               |
| Azure   | IoT\_Hub          | IoT\_Hub   | RoutingDeliveryLatency          |
| Azure   | IoT\_Hub          | IoT\_Hub   | RoutingDataSizeInBytesDelivered |
| Azure   | IoT\_Hub          | IoT\_Hub   | dailyMessageQuotaUsed           |
| Azure   | IoT\_Hub          | IoT\_Hub   | deviceDataUsage                 |
| Azure   | IoT\_Hub          | IoT\_Hub   | deviceDataUsageV2               |
| Azure   | IoT\_Hub          | IoT\_Hub   | totalDeviceCount                |
| Azure   | IoT\_Hub          | IoT\_Hub   | connectedDeviceCount            |
| Azure   | IoT\_Hub          | IoT\_Hub   | configurations                  |
| Azure   | Event\_Grid       | Topics     | DeadLetteredCount               |
| Azure   | Event\_Grid       | Topics     | DeliveryAttemptFailCount        |
| Azure   | Event\_Grid       | Topics     | DeliverySuccessCount            |
| Azure   | Event\_Grid       | Topics     | DroppedEventCount               |
| Azure   | Event\_Grid       | Topics     | MatchedEventCount               |
| Azure   | Event\_Grid       | Topics     | UnmatchedEventCount             |
| Azure   | Stream\_Analytics | Jobs       | ConversionErrors                |
| Azure   | Stream\_Analytics | Jobs       | DeserializationError            |
| Azure   | Stream\_Analytics | Jobs       | DroppedOrAdjustedEvents         |
| Azure   | Stream\_Analytics | Jobs       | EarlyInputEvents                |
| Azure   | Stream\_Analytics | Jobs       | Errors                          |
| Azure   | Stream\_Analytics | Jobs       | InputEventBytes                 |
| Azure   | Stream\_Analytics | Jobs       | InputEventsSourcesBacklogged    |
| Azure   | Stream\_Analytics | Jobs       | InputEventsSourcesPerSecond     |
| Azure   | Stream\_Analytics | Jobs       | OutputWatermarkDelaySeconds     |
| Azure   | Stream\_Analytics | Jobs       | LateInputEvents                 |

# Machine Learning

| Service | Resource Type     | Resource       | Metric               |
| ------- | ----------------- | -------------- | -------------------- |
| AWS     | Amazon\_SageMaker | Training\_Jobs | CPUUtilization       |
| AWS     | Amazon\_SageMaker | Training\_Jobs | MemoryUtilization    |
| AWS     | Amazon\_SageMaker | Training\_Jobs | GPUUtilization       |
| AWS     | Amazon\_SageMaker | Training\_Jobs | GPUMemoryUtilization |
| AWS     | Amazon\_SageMaker | Endpoint       | CPUUtilization       |
| AWS     | Amazon\_SageMaker | Endpoint       | MemoryUtilization    |
| AWS     | Amazon\_SageMaker | Endpoint       | GPUUtilization       |
| AWS     | Amazon\_SageMaker | Endpoint       | GPUMemoryUtilization |
| AWS     | Amazon\_SageMaker | Endpoint       | DiskUtilization      |

# Management Tools

| Service | Resource Type | Resource            | Metric                           |
| ------- | ------------- | ------------------- | -------------------------------- |
| Azure   | Automation    | Automation\_Account | TotalJob                         |
| Azure   | Automation    | Automation\_Account | TotalUpdateDeploymentMachineRuns |
| Azure   | Automation    | Automation\_Account | TotalUpdateDeploymentRuns        |

# Migration

| Service | Resource Type    | Resource | Metric         |
| ------- | ---------------- | -------- | -------------- |
| AWS     | Transfer\_Family | Servers  | bytes\_in      |
| AWS     | Transfer\_Family | Servers  | bytes\_out     |
| Azure   | AzureArc         | Server   | CpuUsageTrends |

# Network

| Service | Resource Type             | Resource                       | Metric                                            |
| ------- | ------------------------- | ------------------------------ | ------------------------------------------------- |
| AWS     | AWS\_Direct\_Connect      | Connection                     | ConnectionState                                   |
| AWS     | AWS\_Direct\_Connect      | Connection                     | ConnectionBpsEgress                               |
| AWS     | AWS\_Direct\_Connect      | Connection                     | ConnectionBpsIngress                              |
| AWS     | AWS\_Direct\_Connect      | Connection                     | ConnectionPpsEgress                               |
| AWS     | AWS\_Direct\_Connect      | Connection                     | ConnectionPpsIngress                              |
| AWS     | AWS\_Direct\_Connect      | Connection                     | ConnectionErrorCount                              |
| AWS     | APIGateway                | ApiGateway\_RestApi            | 5XXError                                          |
| AWS     | APIGateway                | ApiGateway\_RestApi            | Count                                             |
| AWS     | APIGateway                | ApiGateway\_RestApi            | Latency                                           |
| AWS     | APIGateway                | ApiGateway\_RestApi            | 4XXError                                          |
| AWS     | APIGateway                | ApiGateway\_RestApi            | IntegrationLatency                                |
| AWS     | Route53                   | Health\_Checks                 | ChildHealthCheckHealthyCount                      |
| AWS     | Route53                   | Health\_Checks                 | ConnectionTime                                    |
| AWS     | Route53                   | Health\_Checks                 | HealthCheckPercentageHealthy                      |
| AWS     | Route53                   | Health\_Checks                 | HealthCheckStatus                                 |
| AWS     | Route53                   | Health\_Checks                 | SSLHandshakeTime                                  |
| AWS     | Route53                   | Health\_Checks                 | TimeToFirstByte                                   |
| AWS     | Route53                   | Hosted\_Zones                  | DNSQueries                                        |
| AWS     | VPC                       | Transit\_Gateways              | BytesIn                                           |
| AWS     | VPC                       | Transit\_Gateways              | BytesOut                                          |
| AWS     | VPC                       | Transit\_Gateways              | PacketsIn                                         |
| AWS     | VPC                       | Transit\_Gateways              | PacketsOut                                        |
| AWS     | VPC                       | Transit\_Gateways              | PacketDropCountBlackhole                          |
| AWS     | VPC                       | Transit\_Gateways              | PacketDropCountNoRoute                            |
| AWS     | VPN                       | Site-to-Site\_VPN\_Connections | TunnelState                                       |
| Azure   | Front\_Doors              | Front\_Doors                   | BackendHealthPercentage                           |
| Azure   | Front\_Doors              | Front\_Doors                   | BackendRequestCount                               |
| Azure   | Front\_Doors              | Front\_Doors                   | BackendRequestLatency                             |
| Azure   | Front\_Doors              | Front\_Doors                   | BillableResponseSize                              |
| Azure   | Front\_Doors              | Front\_Doors                   | RequestCount                                      |
| Azure   | Front\_Doors              | Front\_Doors                   | RequestSize                                       |
| Azure   | Front\_Doors              | Front\_Doors                   | ResponseSize                                      |
| Azure   | Front\_Doors              | Front\_Doors                   | TotalLatency                                      |
| Azure   | Front\_Doors              | Front\_Doors                   | WebApplicationFirewallRequestCount                |
| Azure   | Virtual\_Networks         | Virtual\_Network\_Gateways     | AverageBandwidth                                  |
| Azure   | Virtual\_Networks         | Virtual\_Network\_Gateways     | TunnelAverageBandwidth                            |
| Azure   | Virtual\_Networks         | Virtual\_Network\_Gateways     | TunnelEgressBytes                                 |
| Azure   | Virtual\_Networks         | Virtual\_Network\_Gateways     | TunnelEgressPackets                               |
| Azure   | Virtual\_Networks         | Virtual\_Network\_Gateways     | TunnelIngressBytes                                |
| Azure   | Virtual\_Networks         | Virtual\_Network\_Gateways     | TunnelIngressPackets                              |
| Azure   | Virtual\_Networks         | Traffic\_Manager\_Profiles     | ProbeAgentCurrentEndpointStateByProfileResourceId |
| Azure   | Virtual\_Networks         | Traffic\_Manager\_Profiles     | QpsByEndpoint                                     |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | ByteCount                                         |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | BytesInDDoS                                       |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | PacketCount                                       |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | PacketsInDDoS                                     |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | TCPBytesInDDoS                                    |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | TCPPacketsInDDoS                                  |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | UDPBytesInDDoS                                    |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | UDPPacketsInDDoS                                  |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | VipAvailability                                   |
| Azure   | Application\_Gateway      | Application\_Gateway           | CapacityUnits                                     |
| Azure   | Application\_Gateway      | Application\_Gateway           | CurrentConnections                                |
| Azure   | Application\_Gateway      | Application\_Gateway           | FailedRequests                                    |
| Azure   | Application\_Gateway      | Application\_Gateway           | HealthyHostCount                                  |
| Azure   | Application\_Gateway      | Application\_Gateway           | Throughput                                        |
| Azure   | Application\_Gateway      | Application\_Gateway           | TotalRequests                                     |
| Azure   | Application\_Gateway      | Application\_Gateway           | UnhealthyHostCount                                |
| Azure   | Firewall                  | Azure\_Firewall                | ApplicationRuleHit                                |
| Azure   | Firewall                  | Azure\_Firewall                | DataProcessed                                     |
| Azure   | Firewall                  | Azure\_Firewall                | FirewallHealth                                    |
| Azure   | Firewall                  | Azure\_Firewall                | NetworkRuleHit                                    |
| Azure   | Firewall                  | Azure\_Firewall                | SNATPortUtilization                               |
| Azure   | Firewall                  | Azure\_Firewall                | Throughput                                        |
| Azure   | Load\_Balancers           | Load\_Balancer                 | VipAvailability                                   |
| Azure   | Load\_Balancers           | Load\_Balancer                 | DipAvailability                                   |
| Azure   | Load\_Balancers           | Load\_Balancer                 | ByteCount                                         |
| Azure   | Load\_Balancers           | Load\_Balancer                 | PacketCount                                       |
| Azure   | Express\_Route            | Express\_Route\_Circuits       | BitsInPerSecond                                   |
| Azure   | Express\_Route            | Express\_Route\_Circuits       | BitsOutPerSecond                                  |
| Azure   | Front\_Door               | Front\_Doors                   | BackendHealthPercentage                           |
| Azure   | Front\_Door               | Front\_Doors                   | BackendRequestCount                               |
| Azure   | Front\_Door               | Front\_Doors                   | BackendRequestLatency                             |
| Azure   | Front\_Door               | Front\_Doors                   | BillableResponseSize                              |
| Azure   | Front\_Door               | Front\_Doors                   | RequestCount                                      |
| Azure   | Front\_Door               | Front\_Doors                   | RequestSize                                       |
| Azure   | Front\_Door               | Front\_Doors                   | ResponseSize                                      |
| Azure   | Front\_Door               | Front\_Doors                   | TotalLatency                                      |
| Azure   | Front\_Door               | Front\_Doors                   | WebApplicationFirewallRequestCount                |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | BytesDroppedDDoS                                  |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | BytesForwardedDDoS                                |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | DdoSTriggerSYNPackets                             |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | DdoSTriggerTCPPackets                             |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | DDoSTriggerUDPPackets                             |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | IfUnderDDoSAttack                                 |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | PacketsDroppedDDoS                                |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | PacketsForwardedDDoS                              |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | SynCount                                          |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | TCPBytesDroppedDDoS                               |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | TCPBytesForwardedDDoS                             |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | TCPPacketsDroppedDDoS                             |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | TCPPacketsForwardedDDoS                           |
| Azure   | Virtual\_Networks         | Public\_IP\_Address            | VipAvailability                                   |
| Azure   | Private\_DNS\_Zones       | Private\_DNS\_Zones            | QueryVolume                                       |
| Azure   | Private\_DNS\_Zones       | Private\_DNS\_Zones            | RecordSetCapacityUtilization                      |
| Azure   | Private\_DNS\_Zones       | Private\_DNS\_Zones            | RecordSetCount                                    |
| Azure   | Private\_DNS\_Zones       | Private\_DNS\_Zones            | VirtualNetworkLinkCapacityUtilization             |
| Azure   | Private\_DNS\_Zones       | Private\_DNS\_Zones            | VirtualNetworkLinkCount                           |
| Azure   | Private\_DNS\_Zones       | Private\_DNS\_Zones            | VirtualNetworkWithRegistrationCapacityUtilization |
| Azure   | Private\_DNS\_Zones       | Private\_DNS\_Zones            | VirtualNetworkWithRegistrationLinkCount           |
| Azure   | DNS\_Zones                | DNS\_Zones                     | QueryVolume                                       |
| Azure   | DNS\_Zones                | DNS\_Zones                     | RecordSetCapacityUtilization                      |
| Azure   | DNS\_Zones                | DNS\_Zones                     | RecordSetCount                                    |
| Azure   | DNS\_Resolvers            | DNS\_Resolvers                 | InboundEndpointCount                              |
| Azure   | DNS\_Resolvers            | DNS\_Resolvers                 | OutboundEndpointCount                             |
| Azure   | DNS\_Forwarding\_Rulesets | DNS\_Forwarding\_Rulesets      | ForwardingRuleCount                               |
| Azure   | DNS\_Forwarding\_Rulesets | DNS\_Forwarding\_Rulesets      | VirtualNetworkLinkCount                           |
| AWS     | VPC                       | Transit\_Gateway\_Attachments  | BytesIn                                           |
| AWS     | VPC                       | Transit\_Gateway\_Attachments  | BytesOut                                          |
| Azure   | Application\_Gateway      | Application\_Gateway           | BackendResponseStatus                             |

# Networking

| Service | Resource Type        | Resource        | Metric                                                                     |
| ------- | -------------------- | --------------- | -------------------------------------------------------------------------- |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/backend\_latencies                      |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/backend\_request\_bytes\_count          |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/backend\_request\_count                 |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/backend\_response\_bytes\_count         |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/frontend\_tcp\_rtt"                     |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/internal/backend\_latencies             |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/internal/request\_bytes\_count          |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/internal/request\_count                 |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/internal/response\_bytes\_count         |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/internal/total\_latencies               |
| GCP     | Network\_Services    | Load\_Balancing | loadbalancing.googleapis.com/https/request\_bytes\_count                   |
| GCP     | VPC                  | Routes          | networking.googleapis.com/vm\_flow/egress\_bytes\_count                    |
| GCP     | VPC                  | Routes          | networking.googleapis.com/vm\_flow/ingress\_bytes\_count                   |
| GCP     | VPC                  | Routes          | networking.googleapis.com/vpc\_flow/predicted\_max\_vpc\_flow\_logs\_count |
| GCP     | VPC                  | Routes          | networking.googleapis.com/cloud\_netslo/active\_probing/probe\_count       |
| GCP     | Hybrid\_Connectivity | VPN\_Gateways   | vpn.googleapis.com/gateway/connections                                     |
| GCP     | Hybrid\_Connectivity | VPN\_Gateways   | vpn.googleapis.com/tunnel\_established                                     |

# Security

| Service | Resource Type | Resource | Metric            |
| ------- | ------------- | -------- | ----------------- |
| Azure   | Key\_Vault    | Vaults   | Availability      |
| Azure   | Key\_Vault    | Vaults   | SaturationShoebox |
| Azure   | Key\_Vault    | Vaults   | ServiceApiHit     |
| Azure   | Key\_Vault    | Vaults   | ServiceApiLatency |
| Azure   | Key\_Vault    | Vaults   | ServiceApiResult  |

# Security Compliance

| Service | Resource Type        | Resource                        | Metric                 |
| ------- | -------------------- | ------------------------------- | ---------------------- |
| AWS     | WAF                  | WebACL                          | AllowedRequests        |
| AWS     | WAF                  | WebACL                          | BlockedRequests        |
| AWS     | WAF                  | WebACL                          | CountedRequests        |
| AWS     | WAF                  | WebACL                          | PassedRequests         |
| AWS     | Certificate\_Manager | Private\_Certificate\_Authority | Time                   |
| AWS     | Certificate\_Manager | Private\_Certificate\_Authority | Success                |
| AWS     | Certificate\_Manager | Private\_Certificate\_Authority | CRLGenerated           |
| AWS     | Certificate\_Manager | Private\_Certificate\_Authority | Failure                |
| AWS     | Certificate\_Manager | Private\_Certificate\_Authority | MisconfiguredCRLBucket |

# Storage

| Service | Resource Type  | Resource          | Metric                                              |
| ------- | -------------- | ----------------- | --------------------------------------------------- |
| AWS     | S3             | Buckets           | BucketSizeBytes                                     |
| AWS     | S3             | Buckets           | NumberOfObjects                                     |
| AWS     | S3             | Buckets           | BytesDownloaded                                     |
| AWS     | S3             | Buckets           | BytesUploaded                                       |
| AWS     | S3             | Buckets           | 5xxErrors                                           |
| AWS     | S3             | Buckets           | TotalRequestLatency                                 |
| AWS     | S3             | Buckets           | 4xxErrors                                           |
| AWS     | EFS            | File\_systems     | BurstCreditBalance                                  |
| AWS     | EBS            | Volumes           | VolumeReadBytes                                     |
| AWS     | EBS            | Volumes           | VolumeWriteBytes                                    |
| AWS     | EBS            | Volumes           | VolumeReadOps                                       |
| AWS     | EBS            | Volumes           | VolumeWriteOps                                      |
| AWS     | EBS            | Volumes           | VolumeTotalReadTime                                 |
| AWS     | EBS            | Volumes           | VolumeTotalWriteTime                                |
| AWS     | EBS            | Volumes           | VolumeIdleTime                                      |
| AWS     | EBS            | Volumes           | VolumeQueueLength                                   |
| AWS     | EBS            | Volumes           | BurstBalance                                        |
| Azure   | Accounts       | Storage\_Accounts | Availability                                        |
| Azure   | Accounts       | Storage\_Accounts | Egress                                              |
| Azure   | Accounts       | Storage\_Accounts | Ingress                                             |
| Azure   | Accounts       | Storage\_Accounts | SuccessE2ELatency                                   |
| Azure   | Accounts       | Storage\_Accounts | SuccessServerLatency                                |
| Azure   | Accounts       | Storage\_Accounts | Transactions                                        |
| Azure   | Accounts       | Storage\_Accounts | UsedCapacity                                        |
| GCP     | Bucket         | Buckets           | received\_bytes\_count                              |
| GCP     | Bucket         | Buckets           | sent\_bytes\_count                                  |
| GCP     | Bucket         | Buckets           | object\_count                                       |
| AWS     | AWS\_Backup    | BackupJob         | NumberOfBackupJobsCompleted                         |
| AWS     | AWS\_Backup    | BackupJob         | NumberOfBackupJobsFailed                            |
| AWS     | AWS\_Backup    | BackupJob         | NumberOfBackupJobsRunning                           |
| AWS     | EBS            | Volumes           | VolumeConsumedReadWriteOps                          |
| AWS     | EBS            | Volumes           | VolumeThroughputPercentage                          |
| Azure   | Storage\_Disks | Disks             | Composite Disk Read Bytes/sec                       |
| Azure   | Storage\_Disks | Disks             | Composite Disk Read Operations/sec                  |
| Azure   | Storage\_Disks | Disks             | Composite Disk Write Bytes/sec                      |
| Azure   | Storage\_Disks | Disks             | Composite Disk Write Operations/sec                 |
| GCP     | Bucket         | Buckets           | storage.googleapis.com/storage/total\_byte\_seconds |
| GCP     | Bucket         | Buckets           | storage.googleapis.com/api/request\_count           |
| OCI     | Block\_Storage | Block\_Volumes    | VolumeReadThroughput                                |
| OCI     | Block\_Storage | Block\_Volumes    | VolumeWriteThroughput                               |
| OCI     | Block\_Storage | Block\_Volumes    | VolumeReadOps                                       |
| OCI     | Block\_Storage | Block\_Volumes    | VolumeWriteOps                                      |
| OCI     | Block\_Storage | Block\_Volumes    | FileSystemReadThroughput                            |
| OCI     | Block\_Storage | Block\_Volumes    | FileSystemWriteThroughput                           |
| OCI     | Block\_Storage | Block\_Volumes    | FileSystemReadRequestsBySize                        |
| OCI     | Block\_Storage | Block\_Volumes    | FileSystemWriteRequestsBySize                       |
| OCI     | Block\_Storage | Block\_Volumes    | FileSystemUsage                                     |
| OCI     | Block\_Storage | Block\_Volumes    | MetadataIOPS                                        |
| Azure   | File\_Storage  | Capacity\_Pools   | VolumePoolAllocatedToVolumeThroughput               |
| Azure   | File\_Storage  | Capacity\_Pools   | VolumePoolProvisionedThroughput                     |
| Azure   | File\_Storage  | Capacity\_Pools   | VolumePoolAllocatedSize                             |
| Azure   | File\_Storage  | Capacity\_Pools   | VolumePoolAllocatedUsed                             |
| Azure   | File\_Storage  | Capacity\_Pools   | VolumePoolTotalLogicalSize                          |

# Web

| Service | Resource Type       | Resource                     | Metric                  |
| ------- | ------------------- | ---------------------------- | ----------------------- |
| Azure   | App\_Services       | Appservice\_Plan             | CpuPercentage           |
| Azure   | App\_Services       | Appservice\_Plan             | MemoryPercentage        |
| Azure   | App\_Services       | Appservice\_Plan             | BytesReceived           |
| Azure   | App\_Services       | Appservice\_Plan             | BytesSent               |
| Azure   | App\_Services       | Appservice\_Plan             | DiskQueueLength         |
| Azure   | App\_Services       | Appservice\_Plan             | HttpQueueLength         |
| Azure   | App\_Services       | Web\_Apps                    | AverageResponseTime     |
| Azure   | App\_Services       | Web\_Apps                    | Http4xx                 |
| Azure   | App\_Services       | Web\_Apps                    | Http5xx                 |
| Azure   | App\_Services       | Web\_Apps                    | Requests                |
| Azure   | App\_Services       | Web\_Apps                    | BytesReceived           |
| Azure   | App\_Services       | Web\_Apps                    | BytesSent               |
| Azure   | App\_Services       | Web\_Apps                    | DiskQueueLength         |
| Azure   | App\_Services       | Web\_Apps                    | HttpQueueLength         |
| Azure   | App\_Services       | Web\_Apps                    | CpuPercentage           |
| Azure   | App\_Services       | Web\_Apps                    | MemoryPercentage        |
| Azure   | Cognitive\_Services | Cognitive\_Service\_Accounts | BlockedCalls            |
| Azure   | Cognitive\_Services | Cognitive\_Service\_Accounts | DataIn                  |
| Azure   | Cognitive\_Services | Cognitive\_Service\_Accounts | DataOut                 |
| Azure   | Cognitive\_Services | Cognitive\_Service\_Accounts | Latency                 |
| Azure   | Cognitive\_Services | Cognitive\_Service\_Accounts | SuccessfulCalls         |
| Azure   | Cognitive\_Services | Cognitive\_Service\_Accounts | TotalCalls              |
| Azure   | Cognitive\_Services | Cognitive\_Service\_Accounts | TotalErrors             |
| Azure   | Cognitive\_Services | Cognitive\_Service\_Accounts | Latency                 |
| Azure   | App\_Services       | Web\_Apps                    | FunctionExecutionCount  |
| Azure   | App\_Services       | Web\_Apps                    | FunctionExecutionUnits  |
| Azure   | App\_Services       | Web\_Apps                    | HttpResponseTime        |
| Azure   | App\_Services       | Web\_Apps                    | AverageMemoryWorkingSet |
| Azure   | App\_Services       | Web\_Apps                    | HealthCheckStatus       |
| Azure   | App\_Services       | Web\_Apps                    | AppConnections          |
