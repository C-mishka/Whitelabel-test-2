---
title: Permissions for Platform GCP Policies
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
  uri: Governance
---
The platform contains various native policies for GCP, each of which requiring a different set of permissions to be enabled in users' GCP cloud environment in order for everything to work as expected.

Below, you can view a comprehensive list of our available platform policies for GCP, their display names, and which permissions are required for each policy.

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

## Platform GCP Policies and Required Permissions

<Table>
  <thead>
    <tr>
      <th>
        Policy Name
      </th>

      <th>
        Display Name
      </th>

      <th>
        Required Permissions
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        GCP\_AUDIT\_BUCKET\_LOGGING\_DISABLED
      </td>

      <td>
        GCP Audit Bucket Logging Disabled CS Policy
      </td>

      <td>
        storage.buckets.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_BUCKET\_LOG\_SINK\_PUBLIC
      </td>

      <td>
        GCP Audit Bucket Log Sink Public CS Policy
      </td>

      <td>
        storage.buckets.list\
        logging.sinks.list\
        orgpolicy.policy.get\
        resourcemanager.projects.get
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_COMPUTE\_PROJECT\_WIDE\_SSH\_KEYS\_ALLOWED
      </td>

      <td>
        GCP Audit Computer Project Wide SSH Keys Allowed CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_COMPUTE\_SECURE\_BOOT\_DISABLED
      </td>

      <td>
        GCP Audit Compute Secure Boot Disabled CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_COMPUTE\_SERIAL\_PORTS\_ENABLED
      </td>

      <td>
        GCP Audit Compute Serial Ports Enabled CS Policy
      </td>

      <td>
        compute.projects.get
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_DEFAULT\_VPC\_NETWORK\_USED
      </td>

      <td>
        GCP Audit Default VPC Network Used CS Policy
      </td>

      <td>
        compute.networks.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_DISK\_ENCRYPTED\_WITHOUT\_CSEK
      </td>

      <td>
        GCP Audit Disk Encrypted Without CSEK CS Policy
      </td>

      <td>
        compute.instances.list\
        compute.disks.get
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_FOR\_UNRESTRICTED\_SERVICE\_ACCESS
      </td>

      <td>
        GCP Audit For Unrestricted Service Access CS Policy
      </td>

      <td>
        compute.networks.list\
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_FULL\_API\_ACCESS
      </td>

      <td>
        GCP Audit Full API Access CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_INSTANCE\_USING\_PUBLIC\_IP\_ADDRESS
      </td>

      <td>
        GCP Audit Instance Using Public IP Address CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_IP\_FORWARDING\_ENABLED
      </td>

      <td>
        GCP Audit IP Forwarding Enabled CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_OS\_LOGIN\_DISABLED
      </td>

      <td>
        GCP Audit OS Login Disabled CS Policy
      </td>

      <td>
        compute.instances.list\
        compute.projects.get
      </td>
    </tr>

    <tr>
      <td>
        GCP\_AUDIT\_SQL\_INSTANCE\_AUTO\_BACKUP\_DISABLED
      </td>

      <td>
        GCP Audit SQL Instance Auto Backup Disabled CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Admin\_Service\_Account
      </td>

      <td>
        GCP Audit Admin Service Account CS Policy
      </td>

      <td>
        resourcemanager.projects.getIamPolicy
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Basic\_User\_Roles\_CS\_Policy
      </td>

      <td>
        GCP Audit Basic User Roles CS Policy
      </td>

      <td>
        resourcemanager.projects.getIamPolicy
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Bigquery\_Dataset\_Encrypted\_Without\_CMEK
      </td>

      <td>
        GCP Audit Bigquery Dataset Encrypted Without CMEK CS Policy
      </td>

      <td>
        bigquery.datasets.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Bigquery\_Table\_CMEK\_Enabled
      </td>

      <td>
        GCP Audit Bigquery Table CMEK Enabled CS Policy
      </td>

      <td>
        bigquery.datasets.list\
        bigquery.tables.get\
        bigquery.tables.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Bucket\_IAM\_Not\_Monitored
      </td>

      <td>
        GCP Audit Bucket IAM Not Monitored CS Policy
      </td>

      <td>
        logging.logMetrics.list\
        monitoring.alertPolicies.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Bucket\_Log\_Locked\_Retention\_Policy\_Set
      </td>

      <td>
        GCP Audit Bucket Log Locked Retention Policy Set CS Policy
      </td>

      <td>
        storage.buckets.list\
        orgpolicy.policy.get\
        logging.sinks.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Bucket\_Object\_Versioning\_Enabled
      </td>

      <td>
        GCP Audit Bucket Object Versioning Enabled CS Policy
      </td>

      <td>
        storage.buckets.list\
        logging.sinks.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Bucket\_Policy\_Only\_Enabled
      </td>

      <td>
        GCP Audit Bucket Policy Only Enabled CS Policy
      </td>

      <td>
        storage.buckets.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Cloud\_DNSSEC\_Disabled
      </td>

      <td>
        GCP Audit Cloud DNSSEC Disabled CS Policy
      </td>

      <td>
        dns.managedZones.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Cloud\_DNS\_Zones\_Signing\_For\_RSASHA1
      </td>

      <td>
        GCP Audit Cloud DNS Zones Signing For RSASHA1 CS Policy
      </td>

      <td>
        dns.managedZones.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Confidential\_Computing\_Disabled
      </td>

      <td>
        GCP Audit VM Instance Confidential Computing Enabled CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Custom\_Role\_Not\_Monitored
      </td>

      <td>
        GCP Audit Custom Role Not Monitored CS Policy
      </td>

      <td>
        logging.logMetrics.list\
        monitoring.alertPolicies.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_DNS\_Logging\_Disabled
      </td>

      <td>
        GCP Audit DNS Logging Disabled CS Policy
      </td>

      <td>
        compute.networks.list\
        dns.policies.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Default\_Service\_Account\_Used
      </td>

      <td>
        GCP Audit VM Not Using Default Service Account CS Policy
      </td>

      <td>
        compute.instances.list\
        iam.serviceAccounts.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Firewall\_Rule\_Logging\_Disabled\_CS\_Policy
      </td>

      <td>
        GCP Audit Firewall Rule Logging Disabled CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_LDAP\_Access
      </td>

      <td>
        GCP Audit For Unrestricted LDAP Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_MEMCACHED\_Access
      </td>

      <td>
        GCP Audit For Unrestricted MEMCACHED Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_MONGODB\_Access
      </td>

      <td>
        GCP Audit For Unrestricted MONGODB Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_MYSQL\_Access
      </td>

      <td>
        GCP Audit For Unrestricted MYSQL Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_NETBIOS\_Access
      </td>

      <td>
        GCP Audit For Unrestricted NETBIOS Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_POP3\_Access
      </td>

      <td>
        GCP Audit For Unrestricted POP3 Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_TELNET\_Access
      </td>

      <td>
        GCP Audit For Unrestricted TELNET Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_CASSANDRA\_Access
      </td>

      <td>
        GCP Audit For Unrestricted CASSANDRA Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_CISCOSECURE\_WEBSM\_Access
      </td>

      <td>
        GCP Audit For Unrestricted CISCOSECURE WEBSM Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_DIRECTORY\_SERVICES\_Access
      </td>

      <td>
        GCP Audit For Unrestricted DIRECTORY SERVICES Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_DNS\_Access
      </td>

      <td>
        GCP Audit For Unrestricted DNS Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_ELASTICSEARCH\_Access
      </td>

      <td>
        GCP Audit For Unrestricted ELASTICSEARCH Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_FTP\_Access
      </td>

      <td>
        GCP Audit For Unrestricted FTP Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_HTTP\_Access
      </td>

      <td>
        GCP Audit For Unrestricted HTTP Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_ORACLEDB\_Access
      </td>

      <td>
        GCP Audit For Unrestricted ORACLEDB Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_POSTGRESQL\_Access
      </td>

      <td>
        GCP Audit For Unrestricted POSTGRESQL Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_RDP\_Access
      </td>

      <td>
        GCP Audit For Unrestricted RDP Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_REDIS\_Access
      </td>

      <td>
        GCP Audit For Unrestricted REDIS Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_SMTP\_Access
      </td>

      <td>
        GCP Audit For Unrestricted SMTP Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_For\_Unrestricted\_SSH\_Access
      </td>

      <td>
        GCP Audit For Unrestricted SSH Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Alpha\_Cluster\_Enabled
      </td>

      <td>
        GCP Audit GKE Alpha Cluster Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_CLUSTER\_BINARY\_AUTHORIZATION\_DISABLED
      </td>

      <td>
        GCP Audit GKE Cluster Binary Authorization Disabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Auto\_Repair\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Auto Repair Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Auto\_Upgrade\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Auto Upgrade Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_COS\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster COS Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Control\_Plane\_Authorized\_Networks\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Control Plane Authorized Networks Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_For\_Application\_Layer\_Secret\_Encryption
      </td>

      <td>
        GCP Audit GKE Cluster For Application Layer Secret Encryption CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Host\_Private\_Google\_Access\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Host Private Google Access Enabled CS Policy
      </td>

      <td>
        container.clusters.list\
        compute.subnetworks.get
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_IP\_Alias\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster IP Alias Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Integrity\_Monitoring\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Integrity Monitoring Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Intranode\_Visibility\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Intranode Visibility Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Legacy\_Metadata\_Disabled
      </td>

      <td>
        GCP Audit GKE Cluster Legacy Metadata Disabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Logging\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Logging Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Monitoring\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Monitoring Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Network\_Policy\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Network Policy Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Nodepool\_Boot\_CMEK\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Nodepool Boot CMEK Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Over\_Privileged\_Scopes
      </td>

      <td>
        GCP Audit GKE Cluster Over Privileged Scopes CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Over\_Privileged\_Service\_Account
      </td>

      <td>
        GCP Audit GKE Cluster Over Privileged Service Account CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Release\_Channel\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Release Channel Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Secure\_Boot\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Secure Boot Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_Workload\_Identity\_Enabled
      </td>

      <td>
        GCP Audit GKE Cluster Workload Identity Enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Cluster\_shielded\_nodes\_enabled
      </td>

      <td>
        GCP Audit GKE Cluster shielded nodes enabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_GKE\_Private\_Cluster\_Disabled\_CS\_Policy
      </td>

      <td>
        GCP Audit GKE Private Cluster Disabled CS Policy
      </td>

      <td>
        container.clusters.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Https\_Load\_Balancer
      </td>

      <td>
        GCP Audit Https Load Balancer CS Policy
      </td>

      <td>
        compute.targetHttpProxies.list\
        compute.globalForwardingRules.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_KMS\_Key\_Rotation
      </td>

      <td>
        GCP Audit KMS Key Rotation CS Policy
      </td>

      <td>
        cloudkms.projects.locations
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_KMS\_Project\_Has\_Owner
      </td>

      <td>
        GCP Audit KMS Project Has Owner CS Policy
      </td>

      <td>
        resourcemanager.projects.getIamPolicy\
        cloudkms.projects.locations
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_KMS\_Role\_Separation
      </td>

      <td>
        GCP Audit KMS Role Separation CS Policy
      </td>

      <td>
        resourcemanager.projects.getIamPolicy
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Log\_Exported
      </td>

      <td>
        GCP Audit Log Exported CS Policy
      </td>

      <td>
        logging.sinks.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Log\_Metrics\_And\_Alerts\_Config\_Monitored
      </td>

      <td>
        GCP Audit Log Metrics And Alerts Config Monitored CS Policy
      </td>

      <td>
        logging.logMetrics.list\
        monitoring.alertPolicies.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Log\_Metrics\_And\_Alerts\_Firewall\_Monitored
      </td>

      <td>
        GCP Audit Log Metrics And Alerts Firewall Monitored CS Policy
      </td>

      <td>
        logging.logMetrics.list\
        monitoring.alertPolicies.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Log\_Metrics\_And\_Alerts\_Network\_Monitored
      </td>

      <td>
        GCP Audit Log Metrics And Alerts Network Monitored CS Policy
      </td>

      <td>
        logging.logMetrics.list\
        monitoring.alertPolicies.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Log\_Metrics\_And\_Alerts\_Route\_Monitored
      </td>

      <td>
        GCP Audit Log Metrics And Alerts Route Monitored CS Policy
      </td>

      <td>
        logging.logMetrics.list\
        monitoring.alertPolicies.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_MYSQL\_Instance\_For\_local\_infile\_Flag
      </td>

      <td>
        GCP Audit MYSQL Instance For local\_infile Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_MYSQL\_Instance\_For\_skip\_show\_database\_Flag
      </td>

      <td>
        GCP Audit MYSQL Instance For skip\_show\_database Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_ORG\_Policy\_Confidential\_VM\_Policy
      </td>

      <td>
        GCP Audit ORG Policy Confidential VM Policy CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_ORG\_Policy\_Location\_Restriction
      </td>

      <td>
        GCP Audit ORG Policy Location Restriction CS Policy
      </td>

      <td>
        compute.instances.list\
        orgpolicy.policy.get\
        resourcemanager.projects.get
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Over\_Privileged\_Service\_Account\_User
      </td>

      <td>
        GCP Audit Over Privileged Service Account User CS Policy
      </td>

      <td>
        resourcemanager.projects.getIamPolicy
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Owner\_Not\_Monitored
      </td>

      <td>
        GCP Audit Owner Not Monitored CS Policy
      </td>

      <td>
        logging.logMetrics.list\
        monitoring.alertPolicies.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_checkpoints\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log min error statement Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_connections\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_checkpoints Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_disconnections\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_connections Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_duration\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_disconnections Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_error\_verbosity\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_duration Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_hostname\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_error\_verbosity Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_lock\_waits\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_hostname Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_min\_duration\_statement\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_lock\_waits Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_min\_error\_statement\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_min\_duration\_statement Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_min\_error\_statement\_Flag\_For\_Severity
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_min\_error\_statement Flag For Severity CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_min\_messages\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_min\_messages Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_parser\_stats\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_parser\_stats Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_planner\_stats\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_planner\_stats Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_statement\_flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_statement Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_statement\_stats\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_statement\_stats Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_temp\_files\_Flag
      </td>

      <td>
        GCP Audit PostgreSQL Instance For log\_temp\_files Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_SQL\_Server\_For\_contained\_database\_authentication\_Flag
      </td>

      <td>
        GCP Audit SQL Server For contained database authentication Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PubSub\_CMEK\_Enabled
      </td>

      <td>
        GCP Audit PubSub CMEK Enabled CS Policy
      </td>

      <td>
        pubsub.topics.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_SQL\_Instance\_Not\_Monitored
      </td>

      <td>
        GCP Audit SQL Instance Not Monitored CS Policy
      </td>

      <td>
        logging.logMetrics.list\
        monitoring.alertPolicies.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_SQL\_Instance\_Using\_Public\_IP\_Address
      </td>

      <td>
        GCP Audit SQL Instance Using Public IP Address CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_SQL\_Server\_For\_cross\_db\_ownership\_chaining\_Flag
      </td>

      <td>
        GCP Audit SQL Server For cross\_db\_ownership\_chaining Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_SQL\_Server\_For\_external\_scripts\_enabled\_Flag
      </td>

      <td>
        GCP Audit SQL Server For external\_scripts\_enabled Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_SQL\_Server\_For\_remote\_access\_Flag
      </td>

      <td>
        GCP Audit SQL Server For remote\_access Flag CS Policy
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_executor\_status
      </td>

      <td>
        GCP\_Audit\_PostgreSQL\_Instance\_For\_log\_executor\_status
      </td>

      <td>
        cloudsql.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_SQL\_Server\_User\_Connections\_Configured
      </td>

      <td>
        GCP Audit SQL Server User Connections Configured CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_SQL\_Server\_User\_Options\_Configured
      </td>

      <td>
        GCP Audit SQL Server User Options Configured CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_SQL\_Trace\_Flag\_3625
      </td>

      <td>
        GCP Audit SQL Trace Flags 3625 CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Service\_Account\_Key\_Not\_Rotated
      </td>

      <td>
        GCP Audit Service Account Key Not Rotated CS Policy
      </td>

      <td>
        iam.serviceAccounts.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Service\_Account\_Role\_Separation
      </td>

      <td>
        GCP Audit Service Account Role Separation CS Policy
      </td>

      <td>
        resourcemanager.projects.getIamPolicy
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Sheiled\_VM\_Instance\_Disabled
      </td>

      <td>
        GCP Audit Sheiled VM Instance Disabled CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Too\_Many\_KMS\_Users
      </td>

      <td>
        GCP Audit Too Many KMS Users CS Policy
      </td>

      <td>
        cloud\_kms.projects.locations
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Unrestricted\_Outbound\_Access
      </td>

      <td>
        GCP Audit For Unrestricted Outbound Access CS Policy
      </td>

      <td>
        compute.firewalls.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_VM\_Instance\_Disk\_Not\_Encrypted\_With\_CMEK
      </td>

      <td>
        GCP Audit VM Instance Disk Not Encrypted With CMEK CS Policy
      </td>

      <td>
        compute.instances.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_VPC\_Flow\_Logs\_Enabled
      </td>

      <td>
        GCP Audit VPC Flow Logs Enabled CS Policy
      </td>

      <td>
        compute.subnetworks.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_VPC\_Private\_Google\_Access\_Enabled
      </td>

      <td>
        GCP Audit VPC Private Google Access Enabled CS Policy
      </td>

      <td>
        compute.subnetworks.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audit\_Weak\_SSL\_Policy
      </td>

      <td>
        GCP Audit Weak SSL Policy CS Policy
      </td>

      <td>
        compute.targetHttpsProxies.list\
        compute.sslPolicies.list\
        compute.targetSslProxies.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Audits\_Bucket\_Encrypted\_Without\_CMEK
      </td>

      <td>
        GCP Audit Bucket Encrypted Without CMEK CS Policy
      </td>

      <td>
        storage.buckets.list
      </td>
    </tr>

    <tr>
      <td>
        GCP\_Disks\_Encryption\_Check
      </td>

      <td>
        GCP Disks Encryption Check CS Policy
      </td>

      <td>
        compute.disks.list
      </td>
    </tr>
  </tbody>
</Table>
