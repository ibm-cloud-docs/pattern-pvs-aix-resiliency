---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, security

---

{{site.data.keyword.attribute-definition-list}}

# Security design
{: #security-design}

The security aspect of the {{site.data.keyword.powerSys_notm}} resiliency on AIX pattern has the following requirements:

- Encrypt data at rest and in transit for the storage layer.

- Protect the boundaries of the application against denial-of-service and application-layer attacks.

## Security design considerations
{: #security-design-aix}

Apply security at every layer of the solution for defense in depth: at the network edge, in the VPCs, on every compute instance, and in the application and database layers. Protect data in transit and at rest according to its classification. Put controls in place that remove the need for direct access to the environment, and log and monitor all direct access when it's needed.

Isolate, secure, manage, and monitor all ingress and egress traffic, and centralize these functions in a hub-and-spoke model through an edge VPC. Establish security and isolation with a combination of security groups, network access control lists (ACLs), and routing and firewall rules in the edge VPC. In PER-enabled workspaces, use network security groups to apply inbound rules to individual {{site.data.keyword.powerSys_notm}} instances. These controls add to the account-level protection that {{site.data.keyword.cloud_notm}} Identity and Access Management (IAM) provides.

Consider the following points:

- Firewalls in the edge VPC can secure and route traffic between the client network and the {{site.data.keyword.cloud_notm}} environment.

- Enable firewall logging if the client's intrusion detection and prevention requirements call for it.

- Route all public and private traffic through the edge VPC for routing, isolation, and logging.

- Use a bastion host in the edge VPC for all administrative access. Log and monitor all bastion access and activity through privileged access management (PAM) services.

- Use trusted profiles and the {{site.data.keyword.powerSys_notm}} metadata service to give instances access to {{site.data.keyword.cloud_notm}} services without storing API keys on the instance.
