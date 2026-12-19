---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-19"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, networking

---

{{site.data.keyword.attribute-definition-list}}

# Architecture decisions for networking
{: #networking-architecture}

| Architecture decision | Requirement | Alternatives | Decision | Rationale |
|---|---|---|---|---|
| Bring your own IP and edge gateway | Provide isolation, security, and edge routing services. | Edge gateways: Palo Alto, Fortinet, and F5, at the client's choice | Gateway: client choice \n \n {{site.data.keyword.vpc_short}} supports bring your own IP | The edge gateway is a client choice based on requirements. \n \n The client can [bring their own subnet](/docs/vpc?topic=vpc-configuring-address-prefixes) IP address range to an {{site.data.keyword.vpc_full}}. \n \n Workspaces connect to the VPCs through PER and {{site.data.keyword.tg_short}}, which advertise routes to the on-premises network. |
| Network segmentation and isolation | Deploy workloads in an isolated environment and enforce information flow policies. | - Subnets \n - Security groups \n - ACLs \n - Network security groups \n - Workspaces | VPCs and subnets \n \n Separate {{site.data.keyword.powerSys_notm}} workspaces and subnets \n \n Network security groups for {{site.data.keyword.powerSys_notm}} instances | Separate VPCs and subnets isolate workloads natively. \n \n Network security groups apply inbound rules to individual instances in PER-enabled workspaces. \n \n Secure Automated Backup with Compass needs a security group with an inbound rule, address prefix, and subnet. |
| Cloud native connectivity to cloud services | Provide a secure connection to cloud services. | - Virtual private endpoints \n - Private cloud service endpoints \n - Public cloud service endpoints | Virtual private endpoints | Virtual private endpoints connect to {{site.data.keyword.cloud_notm}} services by using private IP addresses from a VPC subnet. \n \n PER also provides NAT access to {{site.data.keyword.cloud_notm}} DNS, NTP, and {{site.data.keyword.cos_full_notm}} from the workspace. |
| Landing zone connectivity | Connect across multiple VPCs and to {{site.data.keyword.cloud_notm}} classic and {{site.data.keyword.powerSys_notm}} environments. | {{site.data.keyword.tg_short}} \n \n Power Edge Router (PER) \n \n Global {{site.data.keyword.tg_short}} | Local {{site.data.keyword.tg_short}} \n \n PER | A local {{site.data.keyword.tg_short}} connects {{site.data.keyword.powerSys_notm}} and VPCs in a region, with built-in redundancy. \n \n PER connects each workspace to the {{site.data.keyword.tg_short}}. In each data center, PER consists of two routers with 400 Gbps of aggregate connectivity. For more information, see [Getting started with the Power Edge Router](/docs/power-iaas?topic=power-iaas-per). |
| Landing zone connectivity across regions | Connect across regions. | Global {{site.data.keyword.tg_short}} | Global {{site.data.keyword.tg_short}} | A global {{site.data.keyword.tg_short}} connects classic, VPC, and {{site.data.keyword.powerSys_notm}} resources across regions for replication and orchestration traffic. |
| Domain Name System (DNS) | Resolve DNS names on site. | {{site.data.keyword.dns_full_notm}} \n \n Client DNS servers | Forward DNS queries to client DNS servers on site | This is the default when the client has no requirement for {{site.data.keyword.cloud_notm}} to manage DNS. \n \n Name resolution is required for the backup server connections. \n \n Each private network in a PER workspace supports one DNS server. |
{: caption="Architecture decisions for networking" caption-side="bottom"}
