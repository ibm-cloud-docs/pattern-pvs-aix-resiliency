---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, security

---

{{site.data.keyword.attribute-definition-list}}

# Architecture decisions for security
{: #security-architecture}

The following table lists the security architecture decisions for the {{site.data.keyword.powerSys_notm}} resiliency on AIX pattern.

| Architecture decision | Requirement | Alternatives | Decision | Rationale |
|---|---|---|---|---|
| Encrypt data at rest: workloads | Encrypt data at rest. | Provider-managed keys \n \n Customer-managed keys | {{site.data.keyword.powerSys_notm}} storage encryption with provider-managed keys | * {{site.data.keyword.powerSys_notm}} storage on {{site.data.keyword.IBM_notm}} FlashSystem is encrypted at rest by default. \n * For customer-managed keys, select a key management service for the storage. |
| Encrypt data at rest: backups | Encrypt backups. | | Storage encryption with provider-managed keys | * All objects in {{site.data.keyword.cos_full_notm}} are encrypted with randomly generated keys and an all-or-nothing transform (AONT). \n * Secure Automated Backup with Compass encrypts data in transit and at rest. |
| Identity and access management | Securely authenticate users for platform services and control access to resources consistently across {{site.data.keyword.cloud_notm}}. | | {{site.data.keyword.cloud_notm}} IAM | * Use IAM access policies to give users, service IDs, and trusted profiles access to resources in the account. \n * Use trusted profiles with the {{site.data.keyword.powerSys_notm}} metadata service so that instances don't store API keys. \n * Secure Automated Backup with Compass is integrated with {{site.data.keyword.cloud_notm}} IAM. |
| Key management | Manage the keys that encrypt data at rest. | Provider-managed keys \n \n Key Protect \n \n {{site.data.keyword.hscrypto}} | Provider-managed keys | Storage is encrypted at rest with provider-managed keys by default. Use Key Protect or {{site.data.keyword.hscrypto}} when the client requires control of the keys. |
| Privileged identity and access management | Provide privileged access management services for administration. | Bring your own bastion host \n \n Bring your own bastion host with privileged access management (PAM) software | Bastion host or privileged access gateway with PAM software in the edge VPC \n \n Two-factor authentication through {{site.data.keyword.IBM_notm}} Security Verify | Access remote resources securely over the private network for management; the bastion host is accessed through SSH. Session recording tracks all activity, successful or not, to identify potential threats. \n \n HA and DR Automation can also use {{site.data.keyword.IBM_notm}} Security Verify for multifactor authentication to the orchestrator. |
| Core network protection | * Strict separation of duties \n * Isolated security zones between environments \n * Isolated, private cloud environment | | Separate VPCs, subnets, ACLs, and security groups for VPC workloads \n \n Network security groups for {{site.data.keyword.powerSys_notm}} instances \n \n Virtual firewalls in the edge VPC between VPC and {{site.data.keyword.powerSys_notm}} | * Separate edge and management VPCs connected through a {{site.data.keyword.tg_short}}, with edge firewall capabilities \n * Subnets, security groups, and ACLs for an edge VPC design \n * Network security groups and separate subnets to isolate {{site.data.keyword.powerSys_notm}} instances |
| Threat detection and response | * Boundary protection: the highest level of isolation from external network threats \n * Intrusion detection and prevention at all ingress and egress points \n * Unified threat management (UTM) firewall | Bring your own virtual firewall \n [FortiGate](https://cloud.ibm.com/catalog/content/ibm-fortigate-AP-HA-terraform-deploy-5dd3e4ba-c94b-43ab-b416-c1c313479cec-global){: external} \n [Palo Alto](https://cloud.ibm.com/catalog/content/ibmcloud-vmseries-1.9-6470816d-562d-4627-86a5-fe3ad4e94b30-global){: external} | Bring your own virtual firewall: [FortiGate](https://cloud.ibm.com/catalog/content/ibm-fortigate-AP-HA-terraform-deploy-5dd3e4ba-c94b-43ab-b416-c1c313479cec-global){: external} or [Palo Alto](https://cloud.ibm.com/catalog/content/ibmcloud-vmseries-1.9-6470816d-562d-4627-86a5-fe3ad4e94b30-global){: external} | * Virtual firewall on a virtual server in the edge VPC \n * The client's preference determines the firewall. \n * FortiGate supports native high availability, intrusion prevention, and intrusion detection. |
{: caption="Security architecture decisions" caption-side="bottom"}
