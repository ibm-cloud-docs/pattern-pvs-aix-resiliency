---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, storage

---

{{site.data.keyword.attribute-definition-list}}

# Storage design
{: #storage-design}

Storage resiliency for AIX on {{site.data.keyword.powerSysFull}} depends on having enough capacity for high availability, backup, and disaster recovery. Plan the storage tiers and sizes that each workload needs.

The requirements for the storage aspect of this pattern focus on the following areas:

- Storage to support backups

- Storage to support replication for disaster recovery

{{site.data.keyword.powerSys_notm}} offers the following storage tiers:

- Tier 0: 25 IOPS per GB
- Tier 1: 10 IOPS per GB
- Tier 3: 3 IOPS per GB
- Fixed IOPS: 5,000 IOPS regardless of size, for volumes of 200 GB or less

For more information, see [Storage tiers](/docs/power-iaas?topic=power-iaas-on-cloud-architecture).

## Storage considerations for backups
{: #storage-considerations}

This pattern uses Secure Automated Backup with Compass and the AIX `mksysb` command for backups. Consider the following points when you size and configure them:

- Compass backup servers are preconfigured in {{site.data.keyword.cloud_notm}} data centers. Choose the single copy offering to keep backups in one data center, or the dual copy offering to replicate them to a second region. For dual copy, check that the [data center pairs](/docs/power-iaas?topic=power-iaas-backup-strategies) match your workload locations.
- Consider the size of the workload and data volumes, structured and unstructured data, change and growth rates, and retention policies. For sizing guidance, contact [Cobalt Iron](https://cloud.ibm.com/catalog/services/secure-automated-backup-with-compass){: external}.
- Make sure that the file system has enough space for the `mksysb` image. Generally, 10 - 15 GB is enough, depending on any non-AIX data in `rootvg`. Consider {{site.data.keyword.cos_full_notm}} for storing `mksysb` images.
- Instance snapshots provide a fast, local restore point. A snapshot stays in the same storage pool as its source volumes, and snapshot capacity is billed at 30% of the volume rate. Use snapshots in addition to backups, not in place of them. For more information, see [Snapshots and cloning](/docs/power-iaas?topic=power-iaas-snapshots-cloning).

## Storage considerations for high availability
{: #storage-ha-considerations}

This pattern uses PowerHA SystemMirror Standard Edition for a local high availability cluster. Consider the following points:

- The clustered instances share the volume group. Turn on the **Shareable** setting for these volumes.
- Choose the storage tier and size based on the workload requirements.
- Protect the shared volumes with LVM mirroring. Create the mirror volumes with the anti-affinity option so that each copy comes from a different storage pool.
- Use a 1 GB volume for the Cluster Aware AIX (CAA) repository disk.

## Storage considerations for disaster recovery
{: #dr-storage-considerations}

This pattern uses Global Replication Services (GRS) for disaster recovery. Consider the following points:

- By default, boot volumes aren't replication-enabled. Enable replication on the boot volume when you create the instance, or afterward, so that the boot volume can join the volume group.
- All volumes in a volume group must be in the same storage pool. Limit each volume group to 30 volumes or fewer.
- The storage tier of the primary volume determines the GRS charges. You can change the tier of a replication-enabled primary volume.
- Plan storage for the HA and DR Automation orchestrator. You can choose its storage tier in the advanced orchestrator configuration.

For more information, see [Global Replication Services](/docs/power-iaas?topic=power-iaas-getting-started-GRS).
