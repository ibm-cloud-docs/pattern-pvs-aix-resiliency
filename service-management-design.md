---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-17"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, monitoring, logging

---

{{site.data.keyword.attribute-definition-list}}

# Service management design
{: #service-managment-design}

Service management tools are typically integrated with a central ticketing system to give one view of all operations activities. The tools depend on the client's requirements and the level of management that they want. The [service management architecture decisions](/docs/pattern-pvs-aix-resiliency?topic=pattern-pvs-aix-resiliency-service) provide general guidelines and recommendations.

The service management aspect of this pattern has the following requirement:

- Monitor the usage and performance of the backup, high availability, and disaster recovery components.

Operations management is key to building resilient applications. The following practices support the application availability targets:

- Continuously monitor the application and platform infrastructure to detect failures and degradations.

- Integrate automated monitoring with notification tools to automate problem resolution and respond to incidents quickly.

Monitoring solution components, cloud services, applications, and operational logs is crucial for application availability. With operational monitoring, you can decide whether to fail over to the other site, or whether operations returned to normal after a disruption.

Monitor {{site.data.keyword.cloud_notm}} activity for changes and potential threats that could affect application availability. Implement incident detection, notification, escalation, discovery, and declaration to set realistic objectives that add business value.

Consider the following points:

- Use [{{site.data.keyword.monitoringlong_notm}}](/docs/monitoring?topic=monitoring-about-monitor) to monitor platform metrics for the resources in your {{site.data.keyword.powerSys_notm}} workspace. Provision the {{site.data.keyword.monitoringlong_notm}} instance in the same region as the workspace. You can configure only one instance per region for platform metrics. For more information, see [Monitoring metrics for {{site.data.keyword.powerSys_notm}}](/docs/power-iaas?topic=power-iaas-monitor-sysdig).

- The {{site.data.keyword.monitoringlong_notm}} agent supports Linux only. For operating system metrics on AIX, use AIX tools such as `nmon`, or a third-party monitoring tool that supports AIX.

- Use [{{site.data.keyword.logs_full_notm}}](/docs/cloud-logs?topic=cloud-logs-getting-started) for application, platform, and infrastructure logs.

- Route audit events for {{site.data.keyword.cloud_notm}} services to {{site.data.keyword.logs_full_notm}} through [Activity Tracker Event Routing](/docs/atracker?topic=atracker-getting-started).

- Configure {{site.data.keyword.monitoringlong_notm}} and {{site.data.keyword.logs_full_notm}} to set up alerts, send notifications, and trigger actions.

- Use [{{site.data.keyword.en_full_notm}}](/docs/event-notifications?topic=event-notifications-en-about) to route events from {{site.data.keyword.cloud_notm}} resources to destinations that trigger actions and automate the response to critical incidents. For example, send events to ServiceNow to assign owners, or to an AIOps tool that responds automatically when a file system is full.

- PowerHA SystemMirror recognizes and responds to failures. It uses the Cluster Aware AIX infrastructure to monitor network interfaces, devices, and IP labels, which lets it tell a network failure from a node failure. If the network for a resource group loses connectivity, PowerHA detects the failure and acts to avoid cluster partitioning. PowerHA automatically monitors interfaces on TCP/IP networks, storage area networks, and repository disks.

- Use the event logs and metrics in HA and DR Automation to track failover, failback, and rehearsal operations.

- Secure Automated Backup with Compass provides alerting, notifications, and ticketing, and integrates with {{site.data.keyword.monitoringlong_notm}}, {{site.data.keyword.logs_full_notm}}, and client tools.

- Third-party software such as Splunk and Datadog can also be integrated with {{site.data.keyword.cloud_notm}} for security monitoring, compliance reporting, and operational intelligence.
