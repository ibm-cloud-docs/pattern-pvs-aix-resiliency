---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-19"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, networking

---

{{site.data.keyword.attribute-definition-list}}

# Network design
{: #network-design}

Network design defines how the solution components connect and communicate. For a resilient architecture, it includes choosing the network connections for replication and understanding how bandwidth and distance affect latency.

This pattern uses two regions for disaster recovery. The requirements for the network aspect focus on the following areas:

- Resilient enterprise connectivity to the {{site.data.keyword.powerSys_notm}} disaster recovery environment
- Connectivity between data centers

All {{site.data.keyword.powerSys_notm}} workspaces in this pattern are Power Edge Router (PER) enabled. You can't create a Cloud Connection, a VPN connection, or a GRE tunnel in a PER workspace. Connect on-premises networks through {{site.data.keyword.dl_full_notm}} or through a VPN to a VPC that is attached to the same {{site.data.keyword.tg_short}}. For more information, see [Getting started with the Power Edge Router](/docs/power-iaas?topic=power-iaas-per).
{: important}

## Network design considerations
{: #network-design-considerations}

### Network latency
{: #network-latency}

Network latency is the time that data takes to travel from one point to another across a network. In this pattern, latency affects both high availability and disaster recovery.

Consider the following points:

- Global Replication Services (GRS) requires network latency of 200 ms or less between the two locations of a replication pair. Some pairs are in the same metropolitan area, so check the [supported location pairs](/docs/power-iaas?topic=power-iaas-getting-started-GRS#locations-GRS) when you plan for regional disasters.
- Greater distances typically need asynchronous replication, which is designed for longer distances.
- PowerHA SystemMirror Enterprise Edition with GLVM in synchronous mode adds the latency between zones to every write. Check that the application can tolerate it.

### Replication traffic
{: #replication-traffic}

Replication traffic is the data that moves between systems when information is copied from one location to another.

Consider the following points for backup and disaster recovery traffic:

- GRS replication traffic between {{site.data.keyword.powerSys_notm}} regions travels over the {{site.data.keyword.cloud_notm}} private backbone.
- HA and DR Automation orchestrator traffic between regions travels over the global {{site.data.keyword.tg_short}}.
- Backup traffic flows from the workspace through the local {{site.data.keyword.tg_short}} to the virtual private endpoint in the backup VPC, and then to the Compass backup servers. With the dual copy offering, the backup servers replicate data to a second region over the {{site.data.keyword.cloud_notm}} backbone.
- The effective recovery point objective (RPO) of GRS depends on network throughput. {{site.data.keyword.IBM_notm}} operations alert you when the RPO exceeds 8 hours.

### Access to cloud services
{: #cloud-service-access}

PER includes a Network Address Translation (NAT) device. Instances in a PER workspace can reach the {{site.data.keyword.cloud_notm}} DNS servers, Network Time Protocol (NTP) servers, and {{site.data.keyword.cos_full_notm}} without a proxy. Use direct endpoints to reach {{site.data.keyword.cos_full_notm}} from a PER workspace.

When you create a private network in a PER workspace, you can specify only one DNS server.
{: note}

## Virtual Private Cloud (VPC)
{: #virtual-private-cloud}

This pattern uses multiple VPCs. Client requirements might require more VPCs. The pattern includes the following VPCs:

- Backup VPC: The Secure Automated Backup with Compass automation deploys this VPC.

    Don't deploy other workloads in the backup VPC. It's used only by the backup service.
    {: note}

- Edge VPC: The next-generation firewall (NGFW) is deployed in the edge VPC. The network follows a hub-and-spoke model to provide isolation and centralized security functions. The edge VPC is the hub for all ingress and egress traffic and the central point of connectivity to the on-premises network and all other VPCs. {{site.data.keyword.powerSys_notm}} workspaces connect to the edge VPC through a {{site.data.keyword.tg_short}}, which routes traffic between the VPCs and workspaces in the {{site.data.keyword.cloud_notm}} account.

### Secure Automated Backup with Compass
{: #secure-automated-backup-compass}

When you provision the service from the {{site.data.keyword.cloud_notm}} catalog, an automated process deploys the following components:

- An {{site.data.keyword.vpc_full}} that is used only for backup traffic
- Virtual private endpoints that provide a private connection to the Compass backup servers
- A local {{site.data.keyword.tg_short}}, if one doesn't exist

The backup VPC and the {{site.data.keyword.powerSys_notm}} workspaces must be in the same region and connected through the local {{site.data.keyword.tg_short}}. Attach each workspace that you want to protect to the {{site.data.keyword.tg_short}}.

### High availability clusters
{: #highavailability-clusters}

Each node in a PowerHA cluster needs its own IP address. The cluster also uses a service IP address for the application that it protects. In a cluster within one zone, the service IP address is typically on the same subnet as both nodes.

In a cluster across two zones, each node is in a different workspace with a different subnet. Use a different service IP address at each site, because the same subnet can't be connected twice to a {{site.data.keyword.tg_short}}.
