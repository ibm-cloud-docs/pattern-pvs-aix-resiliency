---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, compute

---

{{site.data.keyword.attribute-definition-list}}

# Compute design
{: #compute-design}

{{site.data.keyword.powerSysFull}} provides compute as virtual server instances. Each instance is a logical partition (LPAR) that subdivides the resources of an IBM Power server, including processors, memory, and network adapters, into smaller logical units. Instances are available with a range of entitled processor, virtual processor, and memory combinations, so you can match each configuration to its workload.

The requirements for the resiliency for {{site.data.keyword.powerSys_notm}} AIX workloads pattern focus on the following areas:

- Compute for the backup components
- Compute for the disaster recovery workloads
- Compute for high availability

## Compute considerations for backups
{: #design-considerations-backups}

Secure Automated Backup with Compass is a fully managed backup service for AIX workloads. You order and configure it from the [Secure Automated Backup with Compass](https://cloud.ibm.com/catalog/services/secure-automated-backup-with-compass){: external} catalog tile. The backup compute is provided as a service. It connects to your {{site.data.keyword.powerSys_notm}} workloads through a backup VPC and a {{site.data.keyword.tg_short}} in your {{site.data.keyword.cloud_notm}} account.

Compass backup servers are preconfigured in {{site.data.keyword.cloud_notm}} data centers. If you choose the dual copy offering, backups are also replicated to a second region. When you provision the service from the catalog, an automated process deploys a VPC and virtual private endpoints that provide a private connection to the Compass backup servers.

Don't add resources to the backup VPC. It's dedicated to the Compass service.
{: tip}

## Compute considerations for high availability
{: #design-considerations-ha}

{{site.data.keyword.IBM_notm}} PowerHA SystemMirror, formerly known as HACMP, is a high availability clustering solution for AIX. It recovers critical applications from hardware and software failures with failure detection, failover, and recovery capabilities.

Consider the following compute requirements for high availability:

- {{site.data.keyword.IBM_notm}} PowerHA SystemMirror Standard Edition fails over between two instances that share the same storage volumes.

- If one instance fails, the second instance takes over the primary role and the workload.

- Size both instances so that either one can run the full workload after a failover.

- Place the two instances on different hosts by using a server placement group with the **Different server** colocation policy.

## Compute considerations for disaster recovery
{: #design-considerations-dr}

{{site.data.keyword.IBM_notm}} Global Replication Services (GRS) provides asynchronous replication for {{site.data.keyword.IBM_notm}} i, AIX, and Linux workloads. GRS replicates storage volumes from one {{site.data.keyword.IBM_notm}} data center to another, and supports failover and failback between the primary and secondary sites.

Consider the following compute requirements for disaster recovery:

- This pattern uses GRS with HA and DR Automation for {{site.data.keyword.powerSys_notm}} as the replication and recovery method.

- HA and DR Automation deploys an orchestrator (ksys) virtual server instance that coordinates failover and failback of the protected instances. The default orchestrator size is 0.5 processor units and 4 GB of memory, which supports up to 30 managed instances. For more than 30 managed instances, use 1 processor unit and 6 GB of memory. If you enable orchestrator high availability, a standby orchestrator is also deployed. For more information, see [Deploying the orchestrator](/docs/dr-automation-powervs?topic=dr-automation-powervs-idep-the-orch).

- Provision enough instances in the recovery location to run replicas of the critical workloads.

- Check that the hardware at the recovery location can run the replicated instances. Locations offer different Power10 and Power11 systems.

- Don't plan new recovery capacity on Power9. Power9 servers (E980 and S922) reach end of life on December 31, 2027, and new deployments on Power9 are restricted.

- For Power11, you select the hardware generation instead of a machine type, and {{site.data.keyword.powerSys_notm}} places the instance on suitable hardware.

- Set the processor compatibility mode of each instance so that it can run on the hardware at both sites.

- To reduce cost at the recovery site, consider a shared processor pool. Also consider VM Flex capacity in HA and DR Automation, which provisions recovery instances with minimal resources and scales them during failover and failover rehearsal.

A shared processor pool (SPP) reserves processor cores on a host and shares them among the instances in the pool. Benefits include better management of processor resources and control of licensing costs by limiting the number of processors that an uncapped instance can use. You can deploy the disaster recovery instances with small entitlements and let them use the reserved cores in the pool during a failover.

When you design a shared processor pool, consider the following points:

- A pool reserves processor cores only. Reserved cores must be a whole number.
- You can add up to 63 pools to a host, in addition to the default pool.
- Pool names must be 2 - 12 characters.

For more information, see [Managing a shared processor pool](/docs/power-iaas?topic=power-iaas-manage-SPP) and [Global Replication Services](/docs/power-iaas?topic=power-iaas-getting-started-GRS).
