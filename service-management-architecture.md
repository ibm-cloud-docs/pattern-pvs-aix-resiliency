---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, monitoring, logging

---

{{site.data.keyword.attribute-definition-list}}

# Architecture decisions for service management
{: #service}

The following table summarizes the service management architecture decisions for the {{site.data.keyword.powerSys_notm}} resiliency on AIX pattern.

| Architecture decision | Requirement | Alternatives | Decision | Rationale |
|---|---|---|---|---|
| Operational monitoring of cloud infrastructure and services | Monitor system health to detect issues that might affect availability and to decide whether to fail over to the other site. | {{site.data.keyword.monitoringlong_notm}} \n \n Bring your own tool | {{site.data.keyword.monitoringlong_notm}} | * {{site.data.keyword.monitoringlong_notm}} provides visibility, alerting, and troubleshooting for {{site.data.keyword.powerSys_notm}} workspaces. \n * It collects platform metrics for {{site.data.keyword.powerSys_notm}} resources and other cloud services in one view. Use one instance in the same region as the workspace. \n * The monitoring agent supports Linux only. Use AIX tools such as `nmon`, or a third-party tool, for AIX operating system metrics. |
| Logging of cloud infrastructure and services | Collect and monitor logs from cloud infrastructure and services. | [{{site.data.keyword.logs_full_notm}}](/docs/cloud-logs?topic=cloud-logs-getting-started) \n \n Bring your own tool | [{{site.data.keyword.logs_full_notm}}](/docs/cloud-logs?topic=cloud-logs-getting-started) | * {{site.data.keyword.logs_full_notm}} collects operational logs from applications, platform resources, and infrastructure, and provides interfaces to view and analyze them. \n * It ingests and integrates with other tools for diagnosis and alerts. \n * Activity Tracker Event Routing sends audit events to {{site.data.keyword.logs_full_notm}}. |
| Alerting | Identify operational issues across the application and infrastructure, and send notifications. | {{site.data.keyword.monitoringlong_notm}}, {{site.data.keyword.logs_full_notm}}, and {{site.data.keyword.en_full_notm}} \n \n Bring your own tool | {{site.data.keyword.monitoringlong_notm}}, {{site.data.keyword.logs_full_notm}}, and {{site.data.keyword.en_full_notm}} | * {{site.data.keyword.monitoringlong_notm}} and {{site.data.keyword.logs_full_notm}} support alerts that detect operational issues and send notifications to target channels. \n * {{site.data.keyword.en_full_notm}} routes alert events to destinations that automate the response. \n * Combine with PagerDuty, ServiceNow, and the client's SIEM for full-stack observability of the application and infrastructure. |
{: caption="Service management architecture decisions" caption-side="bottom"}
