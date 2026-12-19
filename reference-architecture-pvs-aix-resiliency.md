---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-19"

subcollection: pattern-pvs-aix-resiliency

authors:
- name: Jose Ocasio
- name: Anne Mcdermaid

deployment-url:

docs: /docs/pattern-pvs-aix-resiliency

content-type: reference-architecture

keywords: aix, power virtual server, powervs, resiliency, high availability, disaster recovery, backup

---

{{site.data.keyword.attribute-definition-list}}

# {{site.data.keyword.powerSysFull}} resiliency on AIX
{: #power-virtual-server-on-aix}
{: toc-content-type="reference-architecture"}

This baseline solution pattern contains the design and architecture decisions for a {{site.data.keyword.powerSys_notm}} resiliency solution for AIX workloads. Actual solutions depend on the specific requirements that the client sets. The use case for this reference architecture covers the following areas:

- Backup: Secure Automated Backup with Compass, with `mksysb` images in {{site.data.keyword.cos_full_notm}} and instance snapshots for local restore points.
- High availability: A PowerHA SystemMirror Standard Edition cluster of two AIX instances with shared storage in one zone.
- Disaster recovery: Global Replication Services (GRS) between two regions, with HA and DR Automation for {{site.data.keyword.powerSys_notm}} to automate failover and failback.
- Connectivity: {{site.data.keyword.dl_full_notm}}, local and global {{site.data.keyword.tg_short}}, and Power Edge Router (PER) in each region.

Optionally, you can use PowerHA SystemMirror Enterprise Edition with GLVM to place two cluster nodes in two different zones within a region.

![A PowerHA Enterprise Edition cluster that spans two zones in one region. A production instance in zone 1 and a standby instance in zone 2 each have their own data and repository disks, which GLVM keeps in sync.](/images/enhancedpha.svg "PowerHA across two zones"){: caption="PowerHA Enterprise Edition across two zones" caption-side="bottom"}{: external download="enhancedpha.svg"}

## Architecture diagram
{: #architecture-diagram}

![Numbered reference architecture. A primary and a disaster recovery region each contain Direct Link, a local Transit Gateway, an edge VPC with a firewall and bastion host, a Cobalt Iron backup VPC with virtual private endpoints, and a Power Virtual Server workspace behind a Power Edge Router. A global Transit Gateway connects the regions.](/images/resiliencypvsarchnumbered.svg "Resiliency architecture diagram"){: caption="Deploying resilient AIX workloads on {{site.data.keyword.powerSysFull}} reference architecture" caption-side="bottom"}{: external download="resiliencypvsarchnumbered.svg"}

The numbers in the diagram correspond to the following components:

1. The client connects to the environment through {{site.data.keyword.dl_full_notm}} for private connectivity.
2. Direct Link connects to a local {{site.data.keyword.tg_short}}, which routes on-premises traffic to the edge VPC for firewall inspection.
3. The {{site.data.keyword.tg_short}} connects to the management VPC. This VPC hosts the next-generation firewall (NGFW), the management subnets for bastion hosts, and the virtual private endpoints.
4. The backup VPC is deployed by the backup service automation. It's used only for backup traffic, not for workloads.
5. The Cobalt Iron virtual private endpoint communicates with the Cobalt Iron Compass service on {{site.data.keyword.cloud_notm}}.
6. The {{site.data.keyword.powerSys_notm}} workspace is deployed in a Power Edge Router (PER) enabled location and connects to the {{site.data.keyword.tg_short}} through PER.
7. A PowerHA standard cluster is deployed in the same zone and workspace to provide local clustering.
8. The management and workload VPCs from the primary site are also deployed in the disaster recovery region.
9. Global Replication Services (GRS) provides SAN to SAN replication for disaster recovery.
10. The HA and DR Automation orchestrator (ksys) virtual server instance runs in the disaster recovery workspace. An optional standby orchestrator runs in the primary workspace.
11. GRS replication traffic between sites travels over the {{site.data.keyword.IBM_notm}} private backbone.
12. Orchestrator traffic between regions travels over the global {{site.data.keyword.tg_short}}.
13. Optional: A proxy virtual server instance in the management VPC lets the orchestrator reach {{site.data.keyword.cloud_notm}} services. A proxy is required only in the Chennai (`in-che`) and Montréal (`ca-mon`) regions, or for workspaces that aren't PER-enabled.
14. Optional: A PowerHA Enterprise Edition cluster can span two zones in the same region.

## Design scope
{: #design-scope}

The {{site.data.keyword.powerSys_notm}} resiliency for AIX workloads architecture covers design considerations and architecture decisions for the following aspects and domains:

- Compute: Virtual servers, virtualization

- Storage: Primary storage, backup, archive

- Networking: Enterprise connectivity, BYOIP and edge gateways, segmentation and isolation, cloud native connectivity, Domain Name System

- Security: Data security, identity and access management, infrastructure and endpoint security

- Resiliency: Backup and restore, high availability, disaster recovery

- Service management: Monitoring, logging, auditing and tracking, alerting

The Architecture Design Framework provides a consistent approach to designing cloud solutions by addressing requirements across a set of aspects and domains. These areas are technology-agnostic and apply to any enterprise solution. For more information, see [Introduction to the Architecture Design Framework](/docs/architecture-framework?topic=architecture-framework-intro).

The following heat map shows the aspects and domains that this architecture covers.

![Architecture Design Framework heat map. Highlighted domains are listed in the design scope section of this page.](/images/aixheatmap.svg "AIX heat map"){: caption="Resiliency for {{site.data.keyword.powerSys_notm}} AIX workloads heat map" caption-side="bottom"}{: external download="aixheatmap.svg"}

## Requirements
{: #requirements-list}

| Aspect | Requirements |
|---|---|
| Compute | Provide CPU and memory to support resiliency components. |
| Storage | Provide replication-enabled storage to support replication. Provide storage to support client retention schedules. |
| Networking | Provide enterprise to cloud network connectivity to the recovery site. Provide private connectivity between workloads across protected and recovery sites. Deploy workloads in an isolated environment and enforce information flow policies. Provide BYOIP, edge routing, network segmentation, and DNS. |
| Security | Encrypt data at rest and in transit for the storage layer. Protect the boundaries of the application against denial-of-service and application-layer attacks. |
| Resiliency | Provide local operating system level high availability between two AIX virtual server instances. Provide backups to meet data retention requirements for AIX workloads. Design for a recovery time objective (RTO) of 1 hour and a recovery point objective (RPO) of 1 hour. Design for 99.99% infrastructure availability. These values are design targets, not guarantees. |
| Service management | Monitor the usage and performance of the resiliency components. |
{: caption="Resiliency for {{site.data.keyword.powerSys_notm}} requirements" caption-side="bottom"}

## Components
{: #component-list}

| Category | Solution components | How the component is used |
|---|---|---|
| Compute | {{site.data.keyword.powerSys_notm}} virtual server instances | - High availability workload instances  \n - Disaster recovery workload instances  \n - HA and DR Automation orchestrator (ksys) |
| | {{site.data.keyword.vpc_short}} virtual server instances | Compute for the NGFW and management tools |
| Storage | {{site.data.keyword.powerSys_notm}} block storage on {{site.data.keyword.IBM_notm}} FlashSystem | Workload storage and replication-enabled storage for GRS |
| | [{{site.data.keyword.cos_full_notm}}](/docs/cloud-object-storage?topic=cloud-object-storage-about-cloud-object-storage) | - Long-term backup archive  \n - mksysb images  \n - Logs |
| Networking | {{site.data.keyword.dl_full_notm}} | Enterprise to cloud network connectivity |
| | Local {{site.data.keyword.tg_short}} | Connectivity between {{site.data.keyword.powerSys_notm}} workspaces and VPCs in a region |
| | Power Edge Router (PER) | Connectivity between {{site.data.keyword.powerSys_notm}} workspaces and {{site.data.keyword.tg_short}} |
| | Proxy virtual server instance (conditional) | Connectivity between the orchestrator and {{site.data.keyword.cloud_notm}} services where a proxy is required |
| | Virtual private endpoints | Private network access to cloud services such as {{site.data.keyword.logs_full_notm}} and {{site.data.keyword.cos_full_notm}} |
| | [Global {{site.data.keyword.tg_short}}](/docs/transit-gateway?topic=transit-gateway-about) | Connectivity between {{site.data.keyword.powerSys_notm}} and VPCs in different regions |
| | [DNS Services](/docs/dns-svcs?topic=dns-svcs-about-dns-services) | Private DNS resolution |
| Security | Next-generation firewall (NGFW) | Intrusion detection and prevention, and edge firewall capabilities |
| | Network security groups | Per-instance inbound rules in PER-enabled workspaces |
| Resiliency | Secure Automated Backup with Compass | Backups for AIX workloads |
| | Instance snapshots | Fast, local point-in-time restore |
| | PowerHA SystemMirror Standard Edition | Local operating system level high availability between two instances |
| | PowerHA SystemMirror Enterprise Edition with GLVM | High availability between two zones |
| | Global Replication Services and HA and DR Automation for {{site.data.keyword.powerSys_notm}} | SAN to SAN replication and automated failover between two {{site.data.keyword.cloud_notm}} data centers |
| Service management | {{site.data.keyword.monitoringlong_notm}}, {{site.data.keyword.logs_full_notm}}, and Activity Tracker Event Routing | Platform metrics, application and operational logs, and audit events |
{: caption="Resiliency for {{site.data.keyword.powerSys_notm}} components" caption-side="bottom"}
