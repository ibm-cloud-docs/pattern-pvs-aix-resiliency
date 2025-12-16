---

copyright:
  years: 2024
lastupdated: "2024-07-03"

subcollection: pattern-pvs-aix-resiliency

keywords:

---

{{site.data.keyword.attribute-definition-list}}

# Resiliency design
{: #resiliency-design}

The following are resiliency design considerations for the {{site.data.keyword.powerSys_notm}} on AIX pattern. Resiliency is the ability for a workload to meet a specific target Service Level Objective (SLO), Service Level Availability (SLA), or recover from a service disruption and still meet the required SLA. Resiliency needs to be considered at both the infrastructure and application layers across the entire solution.

The following are requirements for the resiliency aspect:

- A backup of all essential AIX data.

- Provide the operating system level high availability.

- Replicate {{site.data.keyword.powerSys_notm}} workloads from a protected site to a recovery site in a different region to enable the failover of workloads if there is a failure in the protected site.

- Failover that meets the required Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO) of the application.

Resiliency needs to be considered for both the infrastructure and application levels. This pattern does not address application or database-specific design.
{: note}

It's important to validate what offerings are available in the regions you are deploying. Check for paired data centers and validate if they meet the deployment criteria for client-specific requirements.

Secure Automated Backup with Compass: The backup offering VPC and the {{site.data.keyword.powerSys_notm}} workspaces should be in the same region and connected by using the local Transit Gateway. Check for Secure Automated Backup with Compass [paired data centers](/docs/power-iaas?topic=power-iaas-backup-strategies#baas)

Global Replication Services: Review the [Locations](/docs/power-iaas?topic=power-iaas-getting-started-GRS) that support a global replication service.


## Resiliency Design Considerations for Backup
{: #backup-considerations}

The Secure Automated Backup with Compass is a fully {{site.data.keyword.cloud_notm}} managed backup solution for AIX workloads.

Here are some key considerations when deploying the Secure Automated Backup with Cobalt solution:

- File-level backup and restore
- Image-level backup and restore
- Policy management down to the directory and file object or type levels
- Backup and archive features that include long-term retention of data
- Backup and restore tool for periodic copies of data and applications to a separate, secondary device or secondary site and then by using those copies to recover the data and applications.
- Compass backup servers are preconfigured in data centers and are also replicated across to the other regions.
- By default, there are 2 copies of data - one in each MZR, service is setup in pairs; validate Secure Automated Backup with Compass [data center pairings](/docs/power-iaas?topic=power-iaas-backup-strategies#baas-dcs).
- Replication frequency: The daily replication is based on the local time zone.

- This third-party product is provided by a vendor outside of {{site.data.keyword.cloud_notm}} and is subject to a separate agreement between you and the third party if you accept their terms. {{site.data.keyword.cloud_notm}} is not responsible for the product and makes no privacy, security, performance, support, or other commitments regarding the product.

For sizing and configuration information, reach out to [Cobalt Iron support](https://www.cobaltiron.com/) For information about the methods, see [Secure Automated Backup with Compass summary](https://cloud.ibm.com/catalog/services/cobalt-iron---secure-automated-backup-with-compass?catalog_query=aHR0cHM6Ly9jbG91ZC5pYm0uY29tL2NhdGFsb2c%2Fc2VhcmNoPWNvbXBhc3Mjc2VhcmNoX3Jlc3VsdHM%3D){: external}.

- The ROI Estimator can be found [ROI Estimator](https://cobaltiron.valuestoryapp.com/savings-calculator/?mediafly_tco_calculator_conversion_source=site-heroslider){: external}.

- Rootvg restore method is required, such as Make System Backup (mksysb) stored/retrieved from Cloud Object Storage. The restored mksysb image applies the AIX configuration details while preserving the {{site.data.keyword.powerSys_notm}} deployed storage and networking resources. For more information, see [mksysb](/docs/power-iaas?topic=power-iaas-restoring-aix-mksysb-image).

-   Check for Secure Automated Backup with Compass [region availability](/docs/power-iaas?topic=power-iaas-ibm-cloud-reg).

- The Compass Commander UI is in the {{site.data.keyword.cloud_notm}} and accessible from the {{site.data.keyword.cloud_notm}} cloud. It is external to the VPC, SSO enabled.

![Baas](images/baas.svg "Baas Diagram"){: caption="Figure 1: Secure Automated Backup with Compass" caption-side="bottom"}{: external download="baas.svg"}

## Design considerations: High availability
{: #ha-considerations}

The local (within AZ) operating system high availability method is with PowerHA Standard Edition.

By default, {{site.data.keyword.powerSys_notm}}s are restarted on a different host system if a hardware failure occurs. PowerHA Standard Edition provides local clustering for ‘mission critical’ workloads. The clustering infrastructure allows you to create and manage multiple systems and system resources as a unified entity. Shared resources enable the cluster to continuously provide essential services to users and applications. Key PowerHA Cluster Functions include heartbeat monitoring for failure detection, activation/release of Highly Available Service IPs, automatic activation of enhanced concurrent (within AZ) / geographically mirrored (between two AZs) volume groups, and start/stop/monitor of applications. Additionally, PowerHA resource groups can be moved between cluster members and sites.

For more information on POWERHA, see [High availability and disaster recovery](/docs/power-iaas?topic=power-iaas-ha-dr).

PowerHA supports resource optimization high availability (ROHA) for AIX instances on {{site.data.keyword.powerSys_notm}}. However, this is not discussed in this pattern, ROHA is another level of automation that is built into PowerHA that might be considered. It enables clustered instances to automatically adjust central processing units (CPUs) and memory resources, which allows organizations to be more efficient in their overall use and consumption of those resources. For more information on configuring and by using ROHA with {{site.data.keyword.powerSys_notm}}, see [Resource Optimized High Availability in Cloud](https://www.ibm.com/docs/en/powerha-aix/7.2.x?topic=administering-resources-optimized-high-availability-in-cloud){: external}.

The following figure shows a configuration that uses PowerHA Standard Edition, the nodes are in the same Availability Zone and configured with shared storage volumes.

![Standard PHA](/images/standardpha.svg "Standard PHA Diagram"){: caption="Figure 2: Local PowerHA Architecture" caption-side="bottom"}{: external download="standardpha.svg"}

In this configuration, both nodes have simultaneous access to the shared disks and own the same disk resources. As the disks are shared, consider using LVM mirroring to protect the data from volume failures. There is no takeover of shared disks if a node leaves the cluster, since the peer node already has the shared volume in a Read-only, varied on state. Once the resources fail over to the peer node, the volume group becomes writeable.

The following figure shows a configuration that uses PowerHA Enhanced Edition with GLVM (sync).

![Enhanced PHA](/images/enhancedpha.svg "Enhanced PHA Diagram"){:caption="Figure 3: Local Enhanced PowerHA Architecture" caption-sid="bottom"}{external download="enhancedpha.svg"}

In this configuration, the nodes are placed into two different Availability Zones, therefore they do not have access to the same storage volumes. GLVM is used to replicate the data between the two nodes. By using sync mode of GLVM, we can make sure that the most recent data is ready to be used on the peer node at all times.

## Resiliency Design Considerations for Disaster Recovery
{: #dr-design}

Secondary data center with Global Replication Service (GRS) and Disaster Recovery Automation (DRA)

The Power Systems Virtual Server service provides a Tier 2 99.95% SLA by default. When a Logical Partition (LPAR) has an outage within the service, it automatically attempts to restart that LPAR on a separate host. For a Tier 3 SLA of 99.99%, the workload is distributed across two data centers. Supporting a 1 hour RTO and 1 hour RPO, the solution that is described in this pattern includes:

- Secondary data center

- SAN to SAN replication paired between two {{site.data.keyword.IBM_notm}} {{site.data.keyword.powerSys_notm}} (PowerVS) workspaces in different data centers.

- Global Replication services (GRS) are based on industry standards {{site.data.keyword.IBM_notm}} Storwize Global Mirror Change Volume Asynchronous replication technology. For more information, see [getting started with GRS](/docs/power-iaas?topic=power-iaas-getting-started-GRS).

The GRS involves two sites, over 300 km apart, where storage replication is enabled. These two sites are fixed and mapped into a one-to-one relationship mode in both directions. These two sites are fixed and are in replication partnership in both directions. You can create a replication-enabled volume from any site, the site from where the request is initiated contains the main volume and play the role of primary. The remote site is auxiliary and contains the auxiliary volumes.

Review the key capabilities for disaster recovery design considerations:

- Volume-based async storage replication that uses Consistency Groups (CG).

- CG Services to create and delete the Replication groups, add and remove volumes, stop and start, and so on.

- Volume services to create, delete, and retype enabled to support mirrored volumes

- Virtual machines services to deploy, delete, attach, detach, clone, and snapshot for mirrored volumes.

When a write operation is issued to a source volume, the changes are typically propagated to the target volume a few seconds after the data is written to the source volume. However, changes can occur on the source volume before the target volume verifies that it received the change. Because consistent copies of data are formed on the secondary site at set intervals, data loss is determined by the amount of time since the last consistency group was formed. If the system fails, Global Mirror might lose some data that was transmitted when the failure occurred.

For more information, see [Global Replication Services Solution using {{site.data.keyword.IBM_notm}} {{site.data.keyword.powerSys_notm}}](https://cloud.ibm.com/media/docs/downloads/power-iaas/Global_Replication_Services_Solution_using_IBM_Power_Virtual_Server.pdf){: external}.

Consider Disaster Recovery Automation (DRA) with GRS integration. With the DRA, simplify and automate operations of the disaster recovery solution. Using the ksys orchestrator web page we can create work groups (WG) for Logical Partitions that we want to protect. The WGs (with all their corresponding LPARs) then can be moved automatically to the secondary site.

Disaster Recovery Automation capabilities:

- Full System Replication for {{site.data.keyword.IBM_notm}} AIX {{site.data.keyword.powerSys_notm}}
    - Replicate your data from between {{site.data.keyword.cloud_notm}} sites
    - Replicate the AIX OS volumes

- Disaster Recovery Services
    - Perform a site switch for WGs on the ksys orchestrator web page.

- Administrative Functions
    - Reduce outage time by activating your application on another {{site.data.keyword.IBM_notm}} site while performing required maintenance

- How to get started: (https://cloud.ibm.com/docs/dr-automation-powervs?topic=dr-automation-powervs-getting-started)

- Validate [data center pairings](/docs/power-iaas?topic=power-iaas-getting-started-GRS) available for global replication service.

The following image illustrates the use of GRS as the DR solution between two cloud data centers.

![GRS](/images/grs.svg "GRS Diagram"){: caption="Figure 3: GRS Architecture" caption-side="bottom"}{: external download="grs.svg"}
