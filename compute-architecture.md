---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, compute

---

{{site.data.keyword.attribute-definition-list}}

# Architecture decisions for compute
{: #compute-decisions}

| Architecture decision | Requirement | Decision | Rationale |
|---|---|---|---|
| High availability workloads within one zone | Provide compute for instances that support high availability within one zone. | {{site.data.keyword.powerSys_notm}} instances in one zone, on different hosts | Use PowerHA SystemMirror Standard Edition. Size each instance to run the full workload after a failover. The instances share storage volumes, which avoids the cost of PowerHA SystemMirror Enterprise Edition and GLVM. |
| High availability workloads across two zones | Provide compute for instances that support high availability in each zone. | {{site.data.keyword.powerSys_notm}} instances in two different zones | Use PowerHA SystemMirror Enterprise Edition with GLVM. Volumes can't be shared across zones, so GLVM synchronizes the data. This option costs more but protects against the loss of a zone. |
| Disaster recovery with manual GRS | Provide compute for instances in both regions. | {{site.data.keyword.powerSys_notm}} instances in two regions with replication-enabled volumes | Compute runs the protected instances in the primary region and their recovery instances in the secondary region. This option has no automation, so it costs less but requires more manual tasks. |
| Disaster recovery with GRS and HA and DR Automation | Provide compute for instances in both regions and for the orchestrator. | {{site.data.keyword.powerSys_notm}} instances in two regions, plus an orchestrator in the disaster recovery region and an optional standby orchestrator in the primary region | Compute runs the protected instances, their recovery instances, and the orchestrators. The orchestrator automates failover, failback, and failover rehearsal. Enable orchestrator high availability so that you can still manage recovery if the primary orchestrator fails. |
| Edge and management VPCs | Provide compute for workloads in the edge and management VPCs. | Virtual servers for VPC | Deploy virtual servers for the firewall, bastion host, and other management tools. |
| Disaster recovery workloads | Provide compute for instances that support disaster recovery. | {{site.data.keyword.powerSys_notm}} instances in a shared processor pool | Match each recovery instance to its workload requirements. A shared processor pool reserves cores for recovery instances that run with small entitlements, which controls cost while capacity stays available for a failover. |
{: caption="Architecture decisions for compute" caption-side="bottom"}
