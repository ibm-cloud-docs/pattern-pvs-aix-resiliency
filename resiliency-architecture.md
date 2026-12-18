---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, high availability, disaster recovery, backup

---

{{site.data.keyword.attribute-definition-list}}

# Architecture decisions for resiliency
{: #resiliency-architecture}

The following table summarizes the resiliency architecture decisions for AIX workloads on {{site.data.keyword.powerSys_notm}}.

| Architecture decision | Requirement | Alternatives | Decision | Rationale |
|---|---|---|---|---|
| Backups | Back up AIX workloads with a managed service. | Image capture and instance snapshots \n \n Secure Automated Backup with Compass \n \n Veeam for AIX \n \n {{site.data.keyword.IBM_notm}} Storage Protect \n \n FalconStor StorSafe VTL \n \n Bring your own backup | Secure Automated Backup with Compass and `mksysb` | Compass is a managed service that supports the AIX operating system. \n \n To restore `rootvg`, use a method such as `mksysb`, with the image stored in and retrieved from {{site.data.keyword.cos_full_notm}}. The restored image applies the AIX configuration while it preserves the storage and network resources that {{site.data.keyword.powerSys_notm}} deployed. \n \n Use instance snapshots as an extra, local restore point. |
| Local high availability with PowerHA SystemMirror Standard Edition | Provide operating system level high availability within one zone. | PowerHA SystemMirror Enterprise Edition with nodes in two zones of the same region | PowerHA SystemMirror Standard Edition | Optimizes local availability by allowing dynamic reconfiguration of running clusters. \n \n Minimizes unscheduled downtime after unplanned cluster component failures. Shared storage without LVM mirroring can be a single point of failure, so use LVM mirroring with the volume anti-affinity option. \n \n This option costs less than PowerHA SystemMirror Enterprise Edition with GLVM, but it can't protect against the loss of a zone. |
| High availability across zones with PowerHA SystemMirror Enterprise Edition and GLVM | Provide operating system level high availability between two zones in a region. | PowerHA SystemMirror Standard Edition within one zone, with nodes on different hosts | PowerHA SystemMirror Enterprise Edition with GLVM | GLVM replicates data between the two zones in a linked PowerHA cluster. Synchronous replication provides the best possible RPO. \n \n This option costs more than PowerHA SystemMirror Standard Edition with shared storage, but it protects the workload from the loss of a zone. |
| High availability automation | Reduce the manual effort to deploy and operate PowerHA clusters. | Manual PowerHA SystemMirror installation and configuration \n \n HA and DR Automation for {{site.data.keyword.powerSys_notm}}, PowerHA AIX for PowerVS plan | Client choice | The PowerHA plan of HA and DR Automation adds up to eight existing instances as cluster nodes, installs PowerHA SystemMirror through an agent, and provides monitoring and Activity Tracker events for the cluster. \n \n {{site.data.keyword.cloud_notm}} manages the orchestration layer. Cluster configuration and application setup remain client-managed. Billing is usage-based. \n \n For more information, see [Architecture for HA and DR Automation for PowerHA](/docs/dr-automation-powervs?topic=dr-automation-powervs-arch-powerha-aix). |
| Disaster recovery with manual GRS setup | Provide a secondary data center with GRS replication and manual configuration of volumes and volume groups. | GRS with HA and DR Automation \n \n GLVM between two data centers | Disaster recovery with manual GRS setup | GRS with manually configured volume groups lets you fail over production instances to the secondary site with {{site.data.keyword.cloud_notm}} CLI commands. This option costs less than HA and DR Automation but requires manual tasks. |
| Disaster recovery with GRS and HA and DR Automation | Provide a secondary data center with GRS replication and automated recovery. | Manually configured GRS and manual takeover of production instances \n \n GLVM between two data centers | Disaster recovery with GRS and HA and DR Automation | HA and DR Automation provides a managed, automated solution with failover rehearsal to protect production instances, at a higher price. |
| Disaster recovery cost optimization | Reduce the cost of the disaster recovery environment. | Shared processor pool \n \n VM Flex capacity in HA and DR Automation \n \n Shared infrastructure for disaster recovery and nonproduction systems | Shared processor pool | A shared processor pool reserves cores in the secondary region. Run the recovery instances with small entitlements to reduce operating cost. \n \n With VM Flex capacity, HA and DR Automation provisions recovery instances with minimal resources and scales their processor and memory during failover and failover rehearsal. Consider it with or instead of a shared processor pool. |
{: caption="Resiliency architecture decisions" caption-side="bottom"}
