---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, storage

---

{{site.data.keyword.attribute-definition-list}}

# Architecture decisions for storage
{: #storage-decisions}

| Architecture decision | Requirement | Alternatives | Decision | Rationale |
|---|---|---|---|---|
| Primary storage for local high availability workloads | Provide highly available storage for local high availability. | Tier 0 (25 IOPS per GB) \n \n Tier 1 (10 IOPS per GB) \n \n Tier 3 (3 IOPS per GB) \n \n Fixed IOPS (5,000 IOPS) | Match the production workload storage tier | The clustered instances share the volumes. Use LVM mirroring across storage pools to remove the shared volumes as a single point of failure. |
| Primary storage for secondary site workloads | Provide storage for disaster recovery workloads by using Global Replication Services (GRS). | Match production storage tiers \n \n Use a different tier at the secondary site | Match production storage tiers | All volumes in a volume group must be in the same storage pool. Matching tiers keeps recovery performance the same as production. GRS charges are based on the tier of the primary volume. |
| Backup storage | Provide highly available storage for backups. | Local storage \n \n {{site.data.keyword.cos_full_notm}} \n \n Managed backup service | Local storage and {{site.data.keyword.cos_full_notm}} for `mksysb` images, and storage that the managed backup service provides | Secure Automated Backup with Compass is a fully managed backup service for AIX and Linux workloads. \n \n Compass offers a single copy option in one data center and a dual copy option that replicates to a second region. Check that the data center pairs match your workload locations. \n \n For sizing and configuration, contact [Cobalt Iron](https://cloud.ibm.com/catalog/services/secure-automated-backup-with-compass){: external}. |
| Long-term backup storage | Provide storage for long-term retention. | | Managed backup storage | Storage is deployed as part of the managed backup service. |
{: caption="Storage architecture decisions" caption-side="bottom"}
