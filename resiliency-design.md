---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, high availability, disaster recovery, backup

---

{{site.data.keyword.attribute-definition-list}}

# Resiliency design
{: #resiliency-design}

Resiliency is the ability of a workload to meet a target service level objective (SLO) or service level agreement (SLA), or to recover from a disruption and still meet it. Consider resiliency at both the infrastructure and application layers across the entire solution.

The resiliency aspect of this pattern has the following requirements:

- Back up all essential AIX data.

- Provide operating system level high availability.

- Replicate {{site.data.keyword.powerSys_notm}} workloads from a protected site to a recovery site in a different region, so that workloads can fail over if the protected site fails.

- Fail over within the recovery time objective (RTO) and recovery point objective (RPO) of the application.

This pattern doesn't address application or database design for resiliency.
{: note}

Validate which offerings are available in the regions where you deploy. Check the paired data centers and confirm that they meet the client's requirements:

- Secure Automated Backup with Compass: The backup VPC and the {{site.data.keyword.powerSys_notm}} workspaces must be in the same region and connected through a local {{site.data.keyword.tg_short}}. For the dual copy offering, check the [data center pairs](/docs/power-iaas?topic=power-iaas-backup-strategies).

- Global Replication Services: Check the [locations](/docs/power-iaas?topic=power-iaas-getting-started-GRS#locations-GRS) that support Global Replication Services.

## Resiliency design considerations for backup
{: #backup-considerations}

Secure Automated Backup with Compass is a fully managed backup service for AIX workloads. It's provided by Cobalt Iron.

Consider the following capabilities and points when you deploy it:

- File-level backup and restore
- Image-level backup and restore
- Policy management down to the directory, file object, or file type
- Backup and archive features, including long-term retention
- Immutable storage for ransomware defense
- Compass backup servers are preconfigured in {{site.data.keyword.cloud_notm}} data centers.
- You choose a single copy offering, which keeps backups in one data center, or a dual copy offering, which replicates backups to a second region. This pattern assumes the dual copy offering. Check the [data center pairs](/docs/power-iaas?topic=power-iaas-backup-strategies) for dual copy.
- The service requires an {{site.data.keyword.cloud_notm}} API key with permission to edit {{site.data.keyword.tg_short}} and to list, read, and create VPCs.
- The Compass Commander user interface runs on {{site.data.keyword.cloud_notm}} outside your VPC, with single sign-on.

This third-party product is provided by a vendor outside of {{site.data.keyword.cloud_notm}} and is subject to a separate agreement between you and the third party if you accept their terms. {{site.data.keyword.cloud_notm}} isn't responsible for the product and makes no privacy, security, performance, support, or other commitments regarding the product.
{: note}

For sizing and configuration information, contact [Cobalt Iron support](https://www.cobaltiron.com/){: external}. For more information about the service, see [Secure Automated Backup with Compass](https://cloud.ibm.com/catalog/services/secure-automated-backup-with-compass){: external}. To estimate savings, use the [ROI estimator](https://cobaltiron.valuestoryapp.com/savings-calculator/?mediafly_tco_calculator_conversion_source=site-heroslider){: external}.

You also need a method to restore `rootvg`, such as an `mksysb` image that is stored in and retrieved from {{site.data.keyword.cos_full_notm}}. The restored `mksysb` image applies the AIX configuration while it preserves the storage and network resources that {{site.data.keyword.powerSys_notm}} deployed. For more information, see [Restoring an AIX mksysb image](/docs/power-iaas?topic=power-iaas-restoring-aix-mksysb-image).

Instance snapshots provide a fast, local restore point, for example before an upgrade. Snapshots stay in the same storage pool as the source volumes, so use them in addition to backups. For more information, see [Snapshots and cloning](/docs/power-iaas?topic=power-iaas-snapshots-cloning).

![Secure Automated Backup with Compass architecture. In the customer account, workspaces in two zones of region 1 connect through a local transit gateway to virtual private endpoints in a backup VPC. The endpoints connect to backup servers in the backup service provider account, which replicate to backup servers in region 2.](/images/baas.svg "Secure Automated Backup with Compass"){: caption="Secure Automated Backup with Compass" caption-side="bottom"}{: external download="baas.svg"}

## Resiliency design considerations for high availability
{: #ha-considerations}

By default, {{site.data.keyword.powerSys_notm}} recovers from host failures through automated remote restart. If a host fails, its instances restart on another host. The operating system reboots, and the applications must restart. Automated remote restart is on by default, and you can turn it off for an individual instance. Pinned instances aren't restarted. Because a remote restart includes a full reboot, use PowerHA SystemMirror for workloads that need faster recovery.

This pattern uses PowerHA SystemMirror Standard Edition for local high availability within one zone. PowerHA clustering lets you create and manage multiple systems and their resources as one unit. Shared resources let the cluster keep providing essential services to users and applications. Key PowerHA functions include the following:

- Heartbeat monitoring for failure detection
- Activation and release of highly available service IP addresses
- Automatic activation of enhanced concurrent volume groups within a zone, or geographically mirrored volume groups across two zones
- Start, stop, and monitoring of applications

You can also move PowerHA resource groups between cluster members and sites.

Consider the following prerequisites for PowerHA on {{site.data.keyword.powerSys_notm}}:

- Use subscription-based PowerHA licenses. Licenses that are bought outside a subscription model aren't eligible on {{site.data.keyword.powerSys_notm}}.
- You don't have access to the Hardware Management Console (HMC), Virtual I/O Server (VIOS), or host system, so PowerHA functions that depend on them aren't available.

For more information about PowerHA, see [High availability and disaster recovery](/docs/power-iaas?topic=power-iaas-ha-dr).

To reduce manual effort, consider the PowerHA AIX for PowerVS plan of HA and DR Automation for {{site.data.keyword.powerSys_notm}}. It adds up to eight existing instances as cluster nodes, installs PowerHA SystemMirror through an agent, and provides monitoring and Activity Tracker events for the cluster. {{site.data.keyword.cloud_notm}} manages the orchestration layer, while cluster configuration and application setup remain your responsibility. For more information, see [Getting started with PowerHA Automation](/docs/dr-automation-powervs?topic=dr-automation-powervs-getting-started-with-powerha-automation-for-power-virtual-server).

PowerHA SystemMirror 7.2.6 SP1 and later support resource optimized high availability (ROHA) functions on {{site.data.keyword.powerSys_notm}}. ROHA adjusts processor and memory resources of clustered instances automatically. This pattern doesn't cover ROHA. For more information, see [Resource Optimized High Availability in Cloud](https://www.ibm.com/docs/en/powerha-aix/7.2.x?topic=administering-resources-optimized-high-availability-in-cloud){: external}.

The following figure shows a PowerHA SystemMirror Standard Edition cluster. The nodes are in the same zone and use shared storage volumes.

![A PowerHA standard cluster. A production instance and a standby instance connect to the same shared data volumes and CAA repository disk.](/images/standardpha.svg "PowerHA within one zone"){: caption="Local PowerHA architecture" caption-side="bottom"}{: external download="standardpha.svg"}

In this configuration, both nodes have access to the shared disks. Because the disks are shared, use LVM mirroring to protect the data from volume failures. When a node leaves the cluster, no disk takeover is needed, because the peer node already has the shared volume group varied on in read-only mode. After the resources fail over to the peer node, the volume group becomes writable.

The following figure shows a configuration that uses PowerHA SystemMirror Enterprise Edition with GLVM in synchronous mode.

![A PowerHA Enterprise Edition cluster across two zones. A production instance in zone 1 and a standby instance in zone 2 each have their own data and repository disks, which GLVM keeps in sync.](/images/enhancedpha.svg "PowerHA across two zones"){: caption="PowerHA Enterprise Edition across two zones" caption-side="bottom"}{: external download="enhancedpha.svg"}

In this configuration, the nodes are in two different zones, so they can't share storage volumes. GLVM replicates the data between the two nodes. In synchronous mode, the most recent data is always ready on the peer node.

This option needs a region with at least two {{site.data.keyword.powerSys_notm}} zones, such as Dallas, Washington DC, São Paulo, Frankfurt, London, Madrid, Mumbai, Chennai, or Sydney. Check the current list in [{{site.data.keyword.powerSys_notm}} locations](/docs/power-iaas?topic=power-iaas-ibm-cloud-reg).

## Resiliency design considerations for disaster recovery
{: #dr-design}

This pattern uses a secondary data center with Global Replication Services (GRS) and HA and DR Automation for {{site.data.keyword.powerSys_notm}}.

Deploying the workload across two data centers supports infrastructure availability targets of up to 99.99%, with an RTO of 1 hour and an RPO of 1 hour. These values are design targets, not service guarantees. The effective RPO of GRS depends on network throughput, and {{site.data.keyword.IBM_notm}} operations alert you only when the RPO exceeds 8 hours. For the availability tiers, see the {{site.data.keyword.IBM_notm}} Redbooks publication [High Availability and Disaster Recovery Solutions in {{site.data.keyword.IBM_notm}} Power Virtual Server](https://www.redbooks.ibm.com/abstracts/sg248603.html){: external}.

The solution includes the following components:

- A secondary data center

- SAN to SAN replication between two {{site.data.keyword.powerSys_notm}} workspaces in different data centers

- Global Replication Services, which is based on {{site.data.keyword.IBM_notm}} Storage Virtualize Global Mirror with Change Volumes asynchronous replication. For more information, see [Global Replication Services](/docs/power-iaas?topic=power-iaas-getting-started-GRS).

GRS replicates storage between two fixed locations that are in a one-to-one replication partnership in both directions. Network latency between them must be 200 ms or less. You can create a replication-enabled volume at either location. The location where you create it holds the primary volume. The remote location is auxiliary and holds the auxiliary volume.

Review the following GRS capabilities:

- Asynchronous, volume-based storage replication that uses volume groups
- Services to create and delete volume groups, add and remove volumes, and start and stop replication
- Volume services to create, delete, and change the tier of replication-enabled volumes
- Instance services to deploy, delete, attach, detach, clone, and snapshot replication-enabled volumes

Consider the following points:

- By default, boot volumes aren't replication-enabled. Enable replication on the boot volume when you create the instance, or afterward, so that the boot volume can join the volume group.
- All volumes in a volume group must be in the same storage pool. Limit each volume group to 30 volumes or fewer.

When the system writes to a source volume, the change typically reaches the target volume a few seconds later. However, the source volume can change before the target volume confirms the earlier change. Consistent copies of the data form at the secondary site at set intervals, so the data loss after a failure depends on the time since the last consistent copy formed.

For more information, see [Global Replication Services solution using {{site.data.keyword.powerSysFull}}](/media/docs/downloads/power-iaas/Global_Replication_Services_Solution_using_IBM_Power_Virtual_Server.pdf){: external}.

HA and DR Automation for {{site.data.keyword.powerSys_notm}} simplifies and automates the disaster recovery solution. In the orchestrator (ksys) user interface, you create workgroups for the instances that you want to protect. You can then move each workgroup, with all its instances, to the secondary site.

HA and DR Automation provides the following capabilities:

- Full system replication for AIX instances, including the operating system volumes
- Site switch for workgroups from the orchestrator user interface
- Failover rehearsal, so that you can test recovery
- Event logs and metrics for recovery operations
- Optional orchestrator high availability with a standby orchestrator
- Planned site switches, so that you can run the application at the other site during maintenance

To get started, see [Getting started with HA and DR Automation](/docs/dr-automation-powervs?topic=dr-automation-powervs-getting-started).

The following figure shows GRS as the disaster recovery solution between two {{site.data.keyword.cloud_notm}} data centers.

![Global Replication Services between Dallas and Washington DC. Data volumes and the AIX root volume group at each site are replicated asynchronously by GRS. A controlling partition runs at the Washington DC site.](/images/grs.svg "Global Replication Services"){: caption="GRS architecture" caption-side="bottom"}{: external download="grs.svg"}
