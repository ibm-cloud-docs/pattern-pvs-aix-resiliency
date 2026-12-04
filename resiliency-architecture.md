---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-04"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, powervs, resiliency

---

{{site.data.keyword.attribute-definition-list}}

# Architecture decisions for resiliency
{: #resiliency-architecture}

The following sections summarize the resiliency architecture decisions for workloads deployed on {{site.data.keyword.vpc_short}} infrastructure.

| Architecture decision | Requirement | Alternatives | Decision | Rationale |
|------|-------|-------|-------|-----|
| Backups | Backup AIX workloads with a managed service | Image capture snapshots and FlashCopy \n \n Secure Automated Backup with Compass \n \n Veeam \n \n {{site.data.keyword.IBM_notm}} Storage Protect \n \n Falconstor VTL \n \n Bring Your Own Backup | Secure Automated Backup with Compass and Make System Backup (mksysb) | Managed service that supports the AIX operating system \n \n To restore rootvg, you need a method like mksysb, which is stored and retrieved from Cloud Object Storage. The restored mksysb image then applies the AIX configuration details while preserving the {{site.data.keyword.powerSys_notm}} deployed storage and networking resources. |
| Local High availability with Standard PowerHA | Local OS level high availability (within the same AZ) | PowerHA enhanced edition, LPAR nodes placed inbetween two AZs within the same region | PowerHA standard edition | Local availability optimization by allowing for the dynamic reconfiguration of running clusters. \n \n Minimize unscheduled downtime in response to unplanned cluster component failures. The shared storage without LVM mirroring can be a single point of failure, therefore LVM mirroring is recommended using volume anti-affinity option. This is less costly as the Enhanced PowerHA with GLVM solution, but also cannot protect from full AZ failure. |
| Local High availability with Enhanced PowerHA and GLVM | Local (within region) OS level high availabilitiy between two different AZs with GLVM | PowerHA standard edition within the same AZ, LPAR nodes placed onto two different Power servers | PowerHA Enhanced edition with GLVM | With GLVM we can replicate our data between the two AZs in a Linked PowerHA cluster setup. We use sync. replication to provide best RPO as possible. This has a higher cost than Standard PowerHA with shared storage option, but it protects the workload from a full AZ failure. |
| Disaster recovery {{site.data.keyword.powerSys_notm}} with manual GRS setup | Secondary data center with GRS replication and manual configuration of the volumes and Volume Replication Groups | Global Replication Services (GRS) with Disaster Recovery automation replication | Disaster recovery with manual GRS setup | Disaster recovery capability with GRS and manual setup of Volume Replication Groups allows users to failover with their production LPARs to the secondary site by using IBM Cloud CLI commands. This has less cost than the GRS with DRA solution, but requires manual tasks. |
| Disaster recovery {{site.data.keyword.powerSys_notm}} with GRS and DRA | Secondary data center with GRS replication and Disaster Recovery Automation | Manually configured Global Replication Services and manual takeover of production LPARs | Disaster recovery with GRS and DRA | Disaster recovery with GRS and DRA provides an easily configured, managed and fully automated solution to protect production LPARs for a higher price. |
| Disaster recovery {{site.data.keyword.powerSys_notm}} workloads: Cost optimization | | Implement a shared processor pool \n Disaster recovery and nonproduction systems to share infrastructure. | Implement a shared processor pool | Set up shared processor pool to reserve capacity in the secondary region. Set up Disaster recovery systems on minimum sized VMs to save operating cost.                                                                               |
{: caption="Resiliency architecture decisions" caption-side="bottom"}
