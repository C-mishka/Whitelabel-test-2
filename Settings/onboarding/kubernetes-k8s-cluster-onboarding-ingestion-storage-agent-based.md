---
title: Kubernetes (K8S) Cluster Onboarding - Ingestion & Storage (Agent Based)
excerpt: This tutorial guides you through onboarding your Kubernetes cluster.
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

The Kubernetes Cluster Onboarding process in Test Customer 1 enables users to connect, monitor, and manage their Kubernetes environments for cost visibility and governance. This agent-based onboarding integrates cluster metrics with Test Customer 1’s FinOps capabilities to deliver accurate cost insights.

During onboarding, users configure cluster settings, choose a storage type (platform-managed or user-specific), and set up data ingestion. A Test Customer 1 Kubernetes Agent is deployed within the cluster to collect utilization and performance metrics using Prometheus. These metrics are periodically uploaded to object storage (such as S3), from where Test Customer 1 processes and visualizes cost and usage data.

# Onboarding Pre-requisites

Before onboarding your Kubernetes cluster to Test Customer 1, ensure the following pre-requisites are met:

1. **Cluster and Access Requirements**
   1. A functioning Kubernetes (K8s) cluster (e.g., AWS EKS) is available and accessible.
   2. The user performing onboarding has the required permissions to access the cluster and associated cloud account in Test Customer 1.
2. **Prometheus Configuration**
   1. Prometheus must be running in the client environment to export node, pod, and container metrics.
   2. The Prometheus endpoint must be reachable from within the Kubernetes cluster by the K8s agent.
   3. Only one Prometheus instance per cluster is required to collect metrics.
   4. If security policies apply, ensure Prometheus certification details (path and certificate) are available for configuration.
   5. The following version list must be adhered to:
      * Prometheus v2.x or higher (Verified - v2.39.1)
      * Kube-State-Metrics: v2.9.0 or later (preferably v2.10.x)
      * cAdvisor: No separate installation needed — it is bundled with the Kubelet. Any Kubernetes version ≥1.20 provides a compatible cAdvisor endpoint.
3. **Network and Security Setup**
   1. Whitelisting between the Test Customer 1 agent cluster and the Prometheus endpoint must be completed to allow secure communication.
   2. Outbound connectivity from the cluster to Test Customer 1 storage endpoints (e.g., S3) must be enabled for metric uploads.
4. **Storage Configuration**
   1. Choose one of the following storage options during onboarding:
      * Platform-managed storage: Uses Test Customer 1’s shared S3 bucket.
      * User-specific storage: Uses customer-managed cloud storage with proper credentials.
5. **Kubernetes Agent Deployment**
   1. The Test Customer 1 Kubernetes Agent YAML file must be downloaded and deployed in the cluster.
6. **Temporary Storage Requirement in the Cluster**
   1. The Kubernetes agent uses the `/tmp` directory as a temporary workspace to download data from Prometheus before uploading it to Amazon S3. This disk-based buffering mechanism helps prevent spikes in memory and CPU usage, even when the volume of data retrieved from Prometheus varies.
   2. Agent logs are also written temporarily to the same location. To manage disk usage, a predefined storage limit is enforced during each synchronization cycle. The agent validates the total log size and automatically removes older logs if the size exceeds 500 MB.
   3. Ensure that the `/tmp` directory is writable and has sufficient disk space to support temporary data files and logs.
7. **Additional Setup**
   1. Have cluster details ready (Cluster ID, Cluster Type, Cloud Provider, Region).
   2. Define cost weightage for CPU, Memory, and GPU (total must equal 100%). _[This is optional]_
   3. Confirm all credentials and endpoints before proceeding with onboarding.

# Kubernetes Cluster Onboarding Steps

Perform the following steps to onboard a Kubernetes cluster:

### 1. Navigate to "Governance"

On the left navigation pane, click **Governance**.

### 2. Click "Account Governance"

Click **Account Governance**.

### 3. Select "Container Services"

Click **Container Services** to access Kubernetes container management options.

<Image alt="Select 'Container Services'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FqsLLqyH63eWMNZFxtc94Zr_doc.png?alt=media&token=396e7248-7efc-479d-a3bb-c7e243ebddf9" />

### 4. Click "Onboard Cluster"

To onboard an AWS EKS cluster account, click **Onboard Cluster**.

<Image alt="Click 'Onboard Cluster'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2F75mvpQjnLSN2NPduKb9JMh_doc.png?alt=media&token=961ea177-0e3f-4d9e-9017-f80668d56b76" />

### 5. Click "Onboard"

Click **Onboard** to proceed with cluster onboarding.

<Image alt="Click 'Onboard'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2Fp4bczLdaWJJYGb9C9qPFFa_doc.png?alt=media&token=cd4a9cce-198e-4bc8-b960-363354b7b2e8" />

### 6. Alternative Step

Alternatively, on the **Container Platform Accounts** screen that displays the list of AWS EKS Clusters, under the **Onboarding Status** column, click **Onboard** corresponding to an appropriate cluster name.

<Image alt="Alternative Step" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FrvEsY39eUt2fkVw3SiD39j_doc.png?alt=media&token=e2fc9d10-15c8-4f70-b9c2-91297d957cda" />

### 7. Select "Cloud Account"

In the **Cloud Account** drop-down list, click to select an account and click **Ok**.

<Image alt="Select 'Cloud Account'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2F7Nk9Jk1FjnT32xiaBX67PL_doc.png?alt=media&token=cbf675ff-6269-4706-ac6e-7b043e6eb096" />

### 8. Select a "Cluster"

In the **Cluster** drop-down list, click to select a cluster and then click **Ok**.

<Image alt="Select a 'Cluster'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FdxKQvLMEK4gWg45WbtxoXG_doc.png?alt=media&token=21e17f4c-a38b-4d76-8193-7772f49219ca" />

### 9. View "Cluster ID" and "Cluster Type"

In the **Cluster ID** field, users can view the cluster they are accessing and in the **Cluster Type** field, they can view the cluster type.

<Image alt="View 'Cluster ID' and 'Cluster Type'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2Fv4Uvs6c1J7bvdV17JQqsC4_doc.png?alt=media&token=03f4cec7-bbf4-49ef-a721-973b1bb66a47" />

### 10. Click "Next"

Click **Next** to go to the next step.

<Image alt="Click 'Next'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2Fdy9fxcGHzMasLbe9LxNKz7_doc.png?alt=media&token=13b23258-0839-4ff2-b52b-3fc2ebdb7ff6" />

### 11. Select and Manage Products

In the **Select and Manage Products** step, the **Active Product(s)** field shows **FinOps**. For the **FinOps** product to be active, ensure that the drop-down at left shows the option **Active**.

<Image alt="Select and Manage Products" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FqxoLeLqpHtvt1VmPcFWVUH_doc.png?alt=media&token=345f5033-a5b7-423e-b5c9-517cf474de72" />

### 12. Click "Next"

Click **Next** to go to the next step.

### 13. Storage Access Step

The **Storage Access Step** helps to configure the storage space from where the platform can access all the metrics that is uploaded by the agent. In the **Storage Access** step, in the **Select Storage Access Type** field, select one of the following options:

* **Platform managed storage:** Use this option to store the metrics in the platform's S3 bucket. This is a shared storage.
* **User specific storage:** Use this option if the user doesn't want to use the shared storage and wants to store the metrics details in a specific location.

<Image alt="Storage Access Step" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FbjbukQWj5gBtVgTMmULHRr_doc.png?alt=media&token=5677af9c-9488-44bd-bcf1-5daeb2f8fbd7" />

### 14. Select "Platform managed storage"

If you select **Platform managed storage**, then no other information needs to be filled and you can proceed to the next step.

### 15. Select "User specific storage"

If you select this option **User specific storage**, then you need to select an appropriate option from the following:

* Select the **Cloud Account Onboarded with Product** checkbox.
* In the **Select Authentication Protocol** field, select either **Assume Role** or **Access Key**.

<Image alt="Select 'User specific storage'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FgAte5TrKCSd4Pn7k4siCbz_doc.png?alt=media&token=f33d6c81-1535-479f-b6fb-a71c01547cd7" />

### 16. Select "Cloud Account Onboarded with Product"

The **Cloud Account Onboarded with Product** checkbox can be used by users when the account is already onboarded with products. While selecting this option, users can specify the storage path where the metrics data will be stored.

If you select the option **Cloud Account Onboarded with Product**, then fill the following fields:

* In the **Select Cloud Account** drop-down list, click to select a cloud account.
* In the **Select Storage Bucket** drop-down list, click to select the storage bucket.
* In the **File Path** box, enter the storage file path.
* Click **Save & Validate**.

<Image alt="Select 'Cloud Account Onboarded with Product'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FqydxZ3X3V8dfkVXft99bZ6_doc.png?alt=media&token=60b8fd9f-9e42-45fe-b13d-0b05c76fb336" />

### 17. Select "Assume Role"

You can select the **Assume Role** field and fill the fields that appears. This option is used for temporary and secure access.

<Image alt="Select 'Assume Role'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FxoH6uwQ6RJmzSTVsjpW8Yn_doc.png?alt=media&token=55ed41d1-2684-4bf0-aa71-f5a93afc170a" />

### 18. Fill Assume Role Credentials

Fill details in the following fields and click **Save & Validate**.

* Role ARN
* External ID
* In MFA Enabled field, select either True or False.
* Select Storage Bucket
* File Path

<Image alt="Fill Assume Role Credentials" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FaytmG1Tnd5HsJfnojP9c2u_doc.png?alt=media&token=2c9ab504-5675-4f61-8283-e050b8868cd6" />

### 19. Select "Access Key"

If you select the authentication protocol type as **Access Key**, then access key or secret key is used for authentication. The users must fill the following access key credentials and then click **Save & Validate**.

* Access Key
* Secret Key
* Select Storage Bucket
* File Path

<Image alt="Select 'Access Key'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FoEzpw18kt9qoTHAuzqKMDM_doc.png?alt=media&token=f832da28-246c-416a-85a1-9d9d79f74df7" />

### 20. Click "Next"

Click **Next** to proceed to the next step.

### 21. Enter "Prometheus Endpoint"

In the **Prometheus Endpoint** box, enter the path where metrics will be uploaded. The endpoint should be accessible by the K8s agent that will be deployed within the cluster.

<Image alt="Enter 'Prometheus Endpoint'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2F6pWVkyhwxgSAGSgdkK6sHJ_doc.png?alt=media&token=1fbbcdfa-edaa-4a26-a0e7-f2a80bdbd0af" />

### 22. Select Certification Confirmation

If Prometheus certification is required, then select the "**Prometheus certification is required for accessing Prometheus endpoint**." checkbox and in the **Path of the Certificate** box, enter the path to the certificate.

<Image alt="Select Certification Confirmation" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FuXzHiJkWgDtt9WXgUVPkUq_doc.png?alt=media&token=d4a974ec-f8ad-420a-9172-1be48897ab7d" />

### 23. Install Kubernetes Agent

In the **Install Kubernetes Agent** section, you can click **Download YAML** to get the YAML code.

The YAML code is used to install the Kubernetes Agent for registering your Kubernetes cluster. The Kubernetes Agent is deployed at the cluster using the YAML code. After this, Prometheus (kube-state-metrics exporter) is used for metrics collection and the data is uploaded to S3 bucket periodically. Next, Test Customer 1 collects the data from the storage, processes the details, and presents the cost insights in FinOps Dashboard for the end-users.

<Image alt="Install Kubernetes Agent" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FnoSBWjas56zbUEixy6SHMq_doc.png?alt=media&token=c0680743-f2c5-4bce-8dde-21bf14558627" />

### 24. YAML Code

The YAML code consists of  docker image that is deployed as a container in the end-user’s Kubernetes cluster. After this code is downloaded in the end-user’s environment, it runs and communicates with Test Customer 1 to fetch details that are to be uploaded. A Kubernetes cluster onboarded into Test Customer 1 has a single Kubernetes container account and that in turn has a unique service account that helps the agent to communicate with Test Customer 1 about the end-user configurations.

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: custom-kube-agent-config
  namespace: default
  labels:
    app: custom-kube-agent
data:
  PROMETHEUS_ENDPOINT: "{{ PROMETHEUS_ENDPOINT }}"
  CLUSTER_SERVICE_ACCOUNT: "{{ CLUSTER_SERVICE_ACCOUNT }}"
  MANAGEMENT_ENDPOINT: "{{ MANAGEMENT_ENDPOINT }}"
---
apiVersion: v1
kind: Secret
metadata:
  name: custom-kube-agent-secret
  namespace: default
  labels:
    app: custom-kube-agent
data:
  CLUSTER_API_KEY: "{{ CLUSTER_API_KEY_BASE64 }}"
  PROMETHEUS_CERTIFICATE: "{{ PROMETHEUS_CERTIFICATE_BASE64 }}"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: custom-kube-agent
  namespace: default
  labels:
    app: custom-kube-agent
spec:
  replicas: 1
  selector:
    matchLabels:
      app: custom-kube-agent
  template:
    metadata:
      labels:
        app: custom-kube-agent
    spec:
      containers:
        - name: custom-kube-agent-container
          image: cscorestack/cs-kubernetes-agent:v1
          imagePullPolicy: Always
          ports:
            - containerPort: 9090
          env:
            - name: PROMETHEUS_ENDPOINT
              valueFrom:
                configMapKeyRef:
                  name: custom-kube-agent-config
                  key: PROMETHEUS_ENDPOINT
            - name: CLUSTER_SERVICE_ACCOUNT
              valueFrom:
                configMapKeyRef:
                  name: custom-kube-agent-config
                  key: CLUSTER_SERVICE_ACCOUNT
            - name: MANAGEMENT_ENDPOINT
              valueFrom:
                configMapKeyRef:
                  name: custom-kube-agent-config
                  key: MANAGEMENT_ENDPOINT
            - name: CLUSTER_API_KEY
              valueFrom:
                secretKeyRef:
                  name: custom-kube-agent-secret
                  key: CLUSTER_API_KEY
            - name: PROMETHEUS_CERTIFICATE
              valueFrom:
                secretKeyRef:
                  name: custom-kube-agent-secret
                  key: PROMETHEUS_CERTIFICATE
          livenessProbe:
            exec:
              command:
                - cat
                - /tmp/healthy
```

### 25. Kubernetes Agent Pre-requisites

* Prometheus should be running in the client environment to export details about node, pod, and container metrics.
* The endpoint should be accessible by the K8s agent that will be deployed within the cluster.
* Each cluster requires a single Prometheus for it to fetch cost insights.
* Whitelisting is required between the agent cluster and Prometheus to enable secure communication that allows the agent to fetch metrics from Prometheus and upload to S3.

### 26. Confirm Kubernetes Agent Installation

After the Kubernetes agent is installed, select the "**I have installed Kubernetes Agent**" checkbox. Note that the Kubernetes Agent can only be deployed by the Technical Support Team of Test Customer 1.

<Image alt="Confirm Kubernetes Agent Installation" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FmUmMQxCGDVwKrHcBtKoyW6_doc.png?alt=media&token=1f91c9aa-5984-4463-a64a-bd540678f028" />

### 27. Click "Next"

Click **Next** to go to the next step.

### 28. Advance Settings

In the **Advance Settings** step, fill the following details:

* In the **Cluster Description** text box, type the cluster description.
* In the **Cost Resolution Frequency** drop-down list, select an appropriate frequency.

### 29. Add Cost Weightage

In the **Cost Weightage** section, enter cost weightages for the following:

* CPU Weight (%)
* Memory Weight (%)
* GPU Weight (%)

The total cost weightage must always be 100%. Cost is calculated based on the weightage percentages defined in this step.

<Image alt="Add Cost Weightage" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FkUFmmzNgubssvgor9qUyBh_doc.png?alt=media&token=ec67a11f-601c-4601-aa76-be5ad0c62439" />

### 30. Click "Finish"

Click **Finish** to complete the onboarding of a new Kubernetes cluster.

<Image alt="Click 'Finish'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2Fx6JhtVJjDTrpxv5uexVgg1_doc.png?alt=media&token=7a30140f-555a-4010-92ab-5f09f9330486" />

The newly onboarded cluster will now appear on the **Container Platform Accounts** page.

# Container Platform Accounts Page

The **Container Platform Accounts** page shows the Kubernetes cluster details. The top card on this page shows -- Accounts with Invalid Credentials, Deactivated Accounts, Not Onboarded Accounts, and Active and Governed Accounts. Count of each of these account categories are also shown next to it and users can also click the link provided at right side of each category to view the list of specific accounts.

<Image alt="Container Platform Accounts Page" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2F9RcAxEDBHcKP3Tha4cyaQ7_doc.png?alt=media&token=f7be373d-c554-4dbf-ab3c-87e1c80cb571" />

Users can view the AWS EKS Cluster details in tabular format. The columns under which details are being displayed are -- Cluster Name, Cluster Type, Cloud Account, Cloud Provider, Region, Onboarding Status, Agent Status, Cluster Status in Cloud, Onboarded By, Created Date, and Actions.

<Image alt="View Cluster Details" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2F6mbJ11pK1jDRFedmtYDctR_doc.png?alt=media&token=e7cfb252-b609-4e41-9773-af7c7652fde8" />

# Additional Actions

* Users can use the **Search** box to search for specific details.
* Use the **Filter** icon on the right side of the screen to hide/display the **ADD+** filter. To apply a filter, click **ADD+**, select an option, and select values for it to apply them.
* Users can also use the **Download** icon located on the right side of the screen to download cluster details.

<Image alt="Additional Actions" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2Fqz99EkEr6ZGv3XY8xmkZ37_doc.png?alt=media&token=fef2f564-e299-4c91-bf69-8a604c168a45" />

# Actions on Cluster

Users can click the ellipses under the **Actions** column and take the following actions on an onboarded cluster:

* Edit Configuration
* View Configuration
* Delete
* Deactivate

<Image alt="Actions on Cluster" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FdqbQSbiDatfCyXqh8VCJfx_doc.png?alt=media&token=17c0c4b9-f145-452c-bc9c-7e3d8e9840f1" />

## Edit Configuration

To edit or update onboarded cluster details, click the ellipses under the **Actions** column and select **Edit Configuration**.

<Image alt="Edit Configuration" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2F5LzCJJeDWNADyoehbwidFi_doc.png?alt=media&token=2e6075b4-5ecd-4083-81ba-2aa62c8a7f9a" />

The **Edit Amazon EKS Container** page appears and users can update the relevant details. Users can click **Next** to go to the next step and make updates. Users must ensure to click **Finish** to save the updates.

<Image alt="Edit Amazon EKS Container" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2F7bd6pRpeYAjkPhDkBZyezu_doc.png?alt=media&token=d37cc374-3638-49ac-8422-897b0a6443f7" />

## View Configuration

To view cluster details, under the **Actions** column, click the ellipses and select **View Configuration**.

<Image alt="Select 'View Configuration'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2Fd7TUPmXqffyzHHmtKBP9G5_doc.png?alt=media&token=410d4692-f76f-40af-8f64-c3c0b3cd2c57" />

The Details tab appears by default and users can go through the **Basic Details, Storage Access, Deployment**, and **Advance Settings** sections to view cluster-related details. You can also go to the **FinOps** tab to view the cost processing details.

<Image alt="View 'Details' Tab" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2F6R4C2kWvEbotLNDYwNh5M4_doc.png?alt=media&token=6e55ef16-d28a-4263-abc8-627f609b3a2f" />

## Delete

To delete a cluster, under the **Actions** column, click the ellipses and select **Delete**.

<Image alt="Select 'Delete'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2Fe2DKWRX7mtytNtGETxrHpn_doc.png?alt=media&token=241a0433-ae3d-4c03-8a6f-8df7e2fd15ee" />

A dialog box appears and users can select **Yes** to delete the cluster account, else they can select **No**.

<Image alt="Select 'Yes' to Delete Cluster Account" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FiaNsT3Y5j7VVEh9oQsyW2K_doc.png?alt=media&token=56032dd5-1a34-42dc-aa4b-f54b03572e7d" />

## Deactivate

To deactivate a cluster, under the **Actions** column, click the ellipses and select **Deactivate**.

<Image alt="Select 'Deactivate'" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2F9FUV9Qod5y181sUdtjPSaM_doc.png?alt=media&token=3bdf6c09-0bfd-4996-932e-b4ef2a208739" />

A dialog box appears and users can select **Yes** to deactivate the cluster account, else they can select **No**.

<Image alt="Select 'Yes' to Deactivate Cluster Account" border={false} src="https://static.guidde.com/v0/qg%2FY2fNFkKOgeVJJu5VRB8YUi2kVh62%2F581RhNiHE3WVW46u5XXg3y%2FpEwztzUEddW2627bd9Yygs_doc.png?alt=media&token=c2dd94e6-2a5f-49b6-be1c-74a171bf76b7" />

You have successfully onboarded your Kubernetes cluster using Test Customer 1.