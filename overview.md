---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, high availability, disaster recovery, backup

---

{{site.data.keyword.attribute-definition-list}}

# Overview
{: #overview}

The Deploying resilient AIX workloads on {{site.data.keyword.powerSysFull}} pattern describes a multi-region solution that includes backup, high availability, and disaster recovery for AIX workloads. Use this pattern as a complete approach to designing a resilient architecture for AIX on {{site.data.keyword.powerSys_notm}}.
{: shortdesc}

The pattern supports the following capabilities:

- Infrastructure availability targets of up to 99.99% when the solution is deployed across two regions. Availability is a design target, not a service guarantee. See [Resiliency design](/docs/pattern-pvs-aix-resiliency?topic=pattern-pvs-aix-resiliency-resiliency-design#dr-design).

- Local high availability that protects workloads from the failure of a single virtual server instance or host.

- Backups that protect AIX workloads against data loss.

- Out-of-region disaster recovery.

This pattern covers {{site.data.keyword.powerSys_notm}} in IBM data centers only. It doesn't cover the {{site.data.keyword.powerSys_notm}} Private Cloud offering in a client location. Global Replication Services (GRS) doesn't replicate between the two offerings.
{: important}

The {{site.data.keyword.powerSys_notm}} resiliency pattern is intended to:

- Accelerate and simplify solution design by providing a standard {{site.data.keyword.cloud_notm}} deployment architecture that follows the {{site.data.keyword.IBM_notm}} Architecture Design Framework.

- Provide a prescriptive, end-to-end solution design, with diagrams, architecture decisions, and the rationale for each cloud component.

- Help ensure that performance, availability, and security requirements can be met.

## Terminology
{: #terminology}

This pattern uses the following terms, which match the [Getting started with {{site.data.keyword.powerSys_notm}}](/docs/power-iaas?topic=power-iaas-getting-started) documentation:

Workspace
:   A container for all {{site.data.keyword.powerSys_notm}} instances in a specific location.

Virtual server instance (LPAR)
:   A {{site.data.keyword.powerSys_notm}} instance. Each instance is a logical partition (LPAR) on an IBM Power server.

Location and region
:   A location is a data center where you create a workspace. A region is a multizone region (MZR) that contains one or more locations.

## Pattern considerations
{: #considerations}

- Back up AIX data with a managed backup service.

- Provide operating system level high availability between two AIX virtual server instances.

- Provide disaster recovery with storage area network (SAN) to SAN replication between two regions.

Validate that each offering is available in the locations where you plan to deploy. See [{{site.data.keyword.powerSys_notm}} locations](/docs/power-iaas?topic=power-iaas-ibm-cloud-reg).
{: note}

Consider resiliency at both the infrastructure and application levels. This pattern doesn't address application or database high availability design. Consider latency between environments before you choose a replication method, and evaluate synchronous and asynchronous options when you design database replication.
{: note}
