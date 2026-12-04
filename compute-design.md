---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-04"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, powervs, resiliency

---

{{site.data.keyword.attribute-definition-list}}

# Compute design
{: #compute-design}

{{site.data.keyword.powerSysFull}} provides infrastructure by using Logical Partitions (LPARS). An LPAR (Logical Partition) subdivides a computer’s resources, including memory, processors, fiber channel cards and ethernet cards into smaller logical units. These LPARs are available with various Entitled CPU, virtual CPU and RAM combinations, allowing users to define configurations that align with their specific use case requirements.

The requirements for the resiliency for {{site.data.keyword.powerSysFull}} AIX workloads pattern focus on the following:

-  The compute aspects required for the backup components.
-  The compute aspects required for the disaster recovery workloads.
-  The compute aspects required to support high availability activities.

## Compute considerations for backups
{: #design-considerations-backups}

Review the following backup method for a Secure Automated Backup with Compass:

This service is a fully managed backup as a service solution for any AIX workloads. It is ordered and configured by using the [Cobalt Iron - Secure Automated Backup with Compass](https://cloud.ibm.com/catalog/services/secure-automated-backup-with-compass){: external}. Compute is deployed as a service and connected to the {{site.data.keyword.powerSysFull}} workloads through a Backup as a Service VPC and a transit gateway in the client {{site.data.keyword.Bluemix_notm}} account.

Compass backup servers are preconfigured in data centers and are also replicated across to the other regions (if dual copy offering was chosen). When a customer provisions the backup offering through IBM Cloud catalog, an automated process deploys the necessary components, including Virtual Private Cloud (VPC) and Virtual Private Endpoints (VPE), to establish a secure private network connection to the Compass backup servers.

It is advisable to avoid allocating any additional resources to the backup VPC, as this VPC is exclusively dedicated to the compass solution.
{: tip}

## Compute considerations for high availability
{: #design-considerations-ha}

{{site.data.keyword.IBM_notm}} PowerHA SystemMirror, formerly known as {{site.data.keyword.IBM_notm}} PowerHA and HACMP, is an {{site.data.keyword.IBM_notm}} solution for high-availability clusters on AIX and Linux platforms. It ensures quick recovery of mission-critical applications from hardware and software failures with advanced failure detection, failover, and recovery capabilities.

The {{site.data.keyword.powerSys_notm}} Resiliency on AIX Pattern involves several compute considerations that must be addressed for high availability. These considerations are essential for ensuring a robust and reliable system.

- {{site.data.keyword.IBM_notm}} PowerHA SystemMirror Standard Edition allows the failover of 2 LPARs sharing the same storage volumes.

- In the event of a failure of one LPAR, the second LPAR automatically assumes the primary role and takes over the workload.

- The setup ensures that AIX LPARs in the same data center have enough resources to fail over to each other and remain available if one fails.

## Compute considerations for disaster recovery
{: #design-considerations-dr}

{{site.data.keyword.IBM_notm}} Global Replication Service (GRS) is a powerful solution that provides asynchronous data replication for {{site.data.keyword.IBM_notm}} iseries, AIX, and Linux workloads. GRS ensures data resilience by replicating storage volumes from one {{site.data.keyword.IBM_notm}} data center to a geographically distant {{site.data.keyword.IBM_notm}} data center. It supports failover and failback mechanisms, allowing workload transitions between primary and secondary sites.

These are key considerations for a successful disaster recovery setup of PowerVS workloads in the {{site.data.keyword.powerSys_notm}} Resiliency Pattern.

- For this pattern, the chosen method involves deploying a secondary site using Global Replication Service (GRS) with Disaster Recovery Automation (DRA) as the replication mechanism.

- The requirements for the ksys orchestrator LPARS, which organize the failover and fallback of protected LPArs, are at least one LPAR with the minimum of (0.25 ent. cpu x 4GB Memory and 20GB boot disk) resources per region. The control LPAR is responsible for managing GRS operations. The ksys orchestrator LPAR ensures consistency, failover, and failback mechanisms during disaster recovery scenarios.

- LPARS for Disaster Recovery Workloads at the secondary data center.

- Ensure sufficient LPAR provisioning in the recovery location to support replicas of critical workloads in the event of a disaster.

- Consider workload optimizations for secondary site LPARS such as shared processor pools.

- The shared processor pool (SPP) allocates processor capacity among multiple LPARs. Unlike shared instances, SPP reserves cores for guaranteed availability, especially in high availability and disaster recovery scenarios.

- A minimum number of shared processor LPARs can be deployed upfront to support replication workloads, allowing their capacity to be scaled up or down as needed.

- The shared processor pool allows the provisioning of the disaster recovery environment at the lowest possible compute configuration. At the time of the disaster recovery event, the LPARs are rehydrated from the reserved compute capacity.

- Optimize the shared processor pool costs by paying for compute capacity when needed.

The shared processor pool (SPP) reserves only compute capacity, not the memory. For more information, see [The shared processor pool](/docs/power-iaas?topic=power-iaas-manage-SPP).

For more information on the Global Replication Service, see [GRS](/docs/power-iaas?topic=power-iaas-getting-started-GRS)
