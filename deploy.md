---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-19"

subcollection: pattern-pvs-aix-resiliency

keywords: aix, power virtual server, powervs, resiliency, powerha, global replication services, dr automation, mksysb

---

{{site.data.keyword.attribute-definition-list}}

# Deploying resilient AIX workloads on {{site.data.keyword.powerSys_notm}}
{: #deploy}

This deployment guide describes how to deploy resilient AIX environments on {{site.data.keyword.powerSysFull}}.
{: shortdesc}

This guide is for clients who need resilient AIX instances across multiple zones and regions. It describes several resiliency scenarios that protect business-critical workloads on AIX. It covers operating system resiliency only, not the application or database layers.

The guide describes how to deploy the following high availability options:

- High availability within one zone
- High availability across two zones

It also describes the following disaster recovery options:

- Disaster recovery with Global Replication Services (GRS)
- Disaster recovery with GRS and HA and DR Automation for {{site.data.keyword.powerSys_notm}}

Finally, it describes how to set up backups and how to restore AIX from `mksysb` images or instance snapshots.

## Before you begin
{: #pvs-before}

Review [Getting started with {{site.data.keyword.powerSys_notm}}](/docs/power-iaas?topic=power-iaas-getting-started), and make sure that the following prerequisites are in place.

### Prerequisites
{: #pvs-prereqs}

- An {{site.data.keyword.cloud_notm}} account with the IAM access to create {{site.data.keyword.powerSys_notm}}, VPC, and {{site.data.keyword.tg_short}} resources.
- A cost estimate for the solution. Use the [{{site.data.keyword.cloud_notm}} cost estimator](https://cloud.ibm.com/estimator){: external}.
- An understanding of the instance lifecycle. Review the [lifecycle of a {{site.data.keyword.powerSys_notm}} instance in an IBM data center](/docs/power-iaas?topic=power-iaas-getting-started#lifecycle-on-cloud).
- PER-enabled workspaces in locations that support the services that you plan to use. See [{{site.data.keyword.powerSys_notm}} locations](/docs/power-iaas?topic=power-iaas-ibm-cloud-reg).
- Connectivity from the on-premises network to the workspace subnets through {{site.data.keyword.dl_full_notm}}, or through a site-to-site or client-to-site VPN to a VPC that is attached to the same {{site.data.keyword.tg_short}}. You can't create a Cloud Connection or a VPN connection in a PER workspace.
- An SSH key in each workspace after you create it.

### Prerequisites for high availability with PowerHA
{: #ha-prereqs}

- Subscription-based PowerHA SystemMirror licenses. Licenses that are bought outside a subscription model aren't eligible on {{site.data.keyword.powerSys_notm}}.
- PowerHA SystemMirror Standard Edition for high availability within one zone.
- PowerHA SystemMirror Enterprise Edition with GLVM for high availability across zones.
- For high availability across zones: two {{site.data.keyword.powerSys_notm}} workspaces in different zones of the same region, connected by a local {{site.data.keyword.tg_short}}. The region must have at least two {{site.data.keyword.powerSys_notm}} zones.

### Prerequisites for disaster recovery with GRS
{: #grs-prereqs}

- Two {{site.data.keyword.powerSys_notm}} workspaces, one in the primary location and one in the secondary location. Choose them from the [supported GRS location pairs](/docs/power-iaas?topic=power-iaas-getting-started-GRS#locations-GRS).
- A global {{site.data.keyword.tg_short}} that connects the two regions.
- The [{{site.data.keyword.cloud_notm}} CLI](/docs/cli?topic=cli-getting-started).

### Prerequisites for GRS with HA and DR Automation
{: #prereqs-grs-dra}

Complete the [HA and DR Automation prerequisites](/docs/dr-automation-powervs?topic=dr-automation-powervs-getting-started). You also need the following resources:

- Two {{site.data.keyword.powerSys_notm}} workspaces from a supported GRS location pair.
- A global {{site.data.keyword.tg_short}} that connects the two regions.
- An API key for the {{site.data.keyword.cloud_notm}} user who deploys HA and DR Automation.
- A proxy server only if the primary or standby workspace is in Chennai (`in-che`) or Montréal (`ca-mon`), or if a workspace isn't PER-enabled. Non-PER workspaces also need extra network configuration. See [PER and non-PER workspace networking](/docs/dr-automation-powervs?topic=dr-automation-powervs-supp-power-edge). Place the proxy on a virtual server instance in a VPC that is attached to the {{site.data.keyword.tg_short}}.

## Deploying high availability with PowerHA SystemMirror Standard Edition in one zone
{: #deployment-steps}

Use the following steps to deploy an AIX PowerHA cluster with shared storage. The two nodes are in the same zone but on different hosts. These steps cover the {{site.data.keyword.cloud_notm}} configuration only, not the PowerHA configuration on AIX.

1. Create a PER-enabled {{site.data.keyword.powerSys_notm}} workspace in one zone.

2. Create a server placement group.

    1. Open the {{site.data.keyword.powerSys_notm}} workspace.
    2. Select **Virtual server instances**.
    3. Select **Server placement groups**, and click **Create group**.
    4. Set the colocation policy to **Different server**.

3. Create two AIX instances in the placement group, and configure them for PowerHA clustering.

    1. Create shared storage volumes for the PowerHA repository disk and the data disks. In the **Create volume** menu, turn on **Shareable**.
    2. Protect the shared volumes with LVM mirroring to avoid a single point of failure. Create the same number of shareable volumes again, and use the anti-affinity option against the first set of volumes. The anti-affinity option places the copies in different storage pools.
    3. Attach the storage volumes to both AIX instances.
    4. Configure LVM on both nodes so that each mirror pair uses volumes from different storage pools. Then configure PowerHA.

You now have two AIX instances on two different hosts, with shared storage that is protected by LVM mirroring.

## Deploying high availability with PowerHA SystemMirror Enterprise Edition and GLVM
{: #deploy-ha-enhanced}

Use the following steps to deploy an AIX PowerHA cluster that synchronizes data across two zones with GLVM in synchronous mode. These steps cover the {{site.data.keyword.cloud_notm}} configuration only, not the PowerHA configuration on AIX.

1. Create two PER-enabled {{site.data.keyword.powerSys_notm}} workspaces, one in each zone.

2. Create a local {{site.data.keyword.tg_short}}, and add both workspaces to it.

3. Create an AIX instance in each workspace, and install PowerHA SystemMirror Enterprise Edition with the GLVM file sets.

    To install GLVM, install the `glvm.rpv.server` file set. AIX instances that are created from an {{site.data.keyword.cloud_notm}} stock image include it in the `/usr/sys/inst.images/installp/ppc` directory.

4. Create a linked cluster (multi-site cluster) with PowerHA, and configure GLVM.

    The two nodes have different subnets and different service IP addresses, because the same subnet can't be connected twice to a {{site.data.keyword.tg_short}}.
    {: note}

## Deploying disaster recovery with GRS and manual configuration
{: #deploy-dr}

Use the following steps to deploy AIX instances with replication-enabled storage volumes that synchronize data across regions. GRS replication is asynchronous, so expect some data loss after a failover.

1. Select two locations from the [supported GRS location pairs](/docs/power-iaas?topic=power-iaas-getting-started-GRS#locations-GRS).

2. Create a {{site.data.keyword.powerSys_notm}} workspace in each location.

3. Create a primary AIX instance in the primary workspace and a secondary AIX instance in the secondary workspace. The secondary instance doesn't need storage volumes.

4. Enable replication on the boot volume of the primary instance. By default, boot volumes aren't replication-enabled. Create the instance with the `ibmcloud pi instance create` command and the `--boot-volume-replication-enabled` and `--replication-sites` options, or enable replication later with the following command. The boot volume must be in a storage pool that supports replication.

    ```text
    ibmcloud pi volume action <boot_volume> --replication-enabled
    ```
    {: codeblock}

5. Create a volume group for GRS in the **Storage volumes** menu of the primary workspace. You can create more than one volume group. Limit each volume group to 30 volumes or fewer, and keep all its volumes in the same storage pool.

6. Create replication-enabled storage volumes in the primary workspace, and attach them to the primary AIX instance. Attach each volume before you add it to a volume group.

7. Add the replication-enabled volumes, including the boot volume, to the volume group that you created in step 5.

8. Wait until the volume group state is **Consistent copying**.

9. GRS creates the auxiliary volumes in the secondary location, but they don't appear in the secondary workspace until you onboard them. Use the {{site.data.keyword.cloud_notm}} CLI to [onboard the auxiliary volumes](/docs/power-iaas?topic=power-iaas-getting-started-GRS#onboarding-an-auxiliary-volume).

10. After the auxiliary volumes appear in the secondary workspace, attach the boot and data volumes to the secondary AIX instance.

11. [Fail over](/docs/power-iaas?topic=power-iaas-getting-started-GRS#failover-sec-loc) from the primary site to the secondary site.

12. [Fail back](/docs/power-iaas?topic=power-iaas-getting-started-GRS#fallback-prim-loc) from the secondary site to the primary site.

13. To remove GRS volumes, see [Deleting a replication-enabled volume](/docs/power-iaas?topic=power-iaas-getting-started-GRS#delete-prime-vol).

## Deploying disaster recovery with HA and DR Automation
{: #deploy-dra}

Use the following steps to deploy AIX instances with replication-enabled storage volumes that synchronize data across regions, with HA and DR Automation for {{site.data.keyword.powerSys_notm}} to automate failover and failback. GRS replication is asynchronous, so expect some data loss after a failover.

1. Create two {{site.data.keyword.powerSys_notm}} workspaces in two different regions that form a supported GRS location pair.

2. Create the primary AIX instance with replication-enabled boot and data volumes, and add the volumes to a volume group. See steps 3 - 8 in [Deploying disaster recovery with GRS and manual configuration](#deploy-dr).

3. Create a global {{site.data.keyword.tg_short}}, and add the primary workspace to it. After you deploy the orchestrator, check that the secondary workspace is also connected to the {{site.data.keyword.tg_short}}, and add it if it isn't.

4. If the primary or standby workspace is in Chennai (`in-che`) or Montréal (`ca-mon`), or if a workspace isn't PER-enabled, create a VPC and a proxy server for the orchestrator. See [PER and non-PER workspace networking](/docs/dr-automation-powervs?topic=dr-automation-powervs-supp-power-edge).

5. In the {{site.data.keyword.cloud_notm}} catalog, search for **HA and DR Automation for {{site.data.keyword.powerSys_notm}}**. Select the pricing plan, enter a service name and a resource group, and create the service.

6. Open the service from the {{site.data.keyword.cloud_notm}} resource list. The setup page opens for the initial configuration.

7. Complete the configuration, and click **Deploy orchestrator**. For the current field descriptions, see [Deploying the orchestrator](/docs/dr-automation-powervs?topic=dr-automation-powervs-idep-the-orch).

    | Field | Value |
    |---|---|
    | Orchestrator HA | Select **Enable** to deploy a primary and a standby orchestrator, or **Disable** to deploy the primary orchestrator only. This pattern recommends **Enable**. |
    | DR orchestrator name | Any name. |
    | DR orchestrator password | The password for the orchestrator user interface. It must include an uppercase letter, a lowercase letter, and a number. |
    | {{site.data.keyword.cloud_notm}} API key | The API key for the user who deploys the service. |
    | Location type | Selected by default, based on the deployment model. |
    | DR location | The location of the secondary workspace, where the instances are recovered. The orchestrator is placed there. |
    | DR {{site.data.keyword.powerSys_notm}} workspace | The name of the secondary workspace in the DR location. |
    | DR orchestrator networks | The subnets for the orchestrator. |
    | Use a secret | Turn off to select the name of an SSH key, or turn on to use a key from Secrets Manager. |
    | Standby orchestrator settings | If orchestrator HA is enabled, the standby orchestrator name, workspace, SSH key, and networks. |
    | Enable MFA | Optional. Select to use {{site.data.keyword.IBM_notm}} Security Verify for multifactor authentication, and enter the client ID, client secret, and tenant name. |
    | Advanced orchestrator configuration | The storage tier and machine type for the orchestrator. The default size is 0.5 processor units and 4 GB of memory, for up to 30 managed instances. For more instances, use 1 processor unit and 6 GB of memory. \n \n Proxy details, required only for Chennai, Montréal, or workspaces that aren't PER-enabled: the private IP address and port of the proxy server, for example `10.83.64.5:3128`. |
    | Separate {{site.data.keyword.cloud_notm}} account | Turn on if the managed instances are in a different account, and enter the API key for that account. |
    {: caption="Guidance for the configuration fields" caption-side="bottom"}

8. Open the orchestrator user interface in a web browser. For more information, see [Managing external orchestrator GUI](/docs/dr-automation-powervs?topic=dr-automation-powervs-manage-exter).

    ```text
    https://<orchestrator_private_IP>:3000
    ```
    {: codeblock}

9. After the orchestrator is deployed, the orchestrator user interface opens on the **Add Sites** page. Enter the source site and target site, select their regions, and click **Save & Next**. The sites must be a supported GRS location pair. If you enabled orchestrator HA, click **Enable KsysHA** and enter the IP address of the standby orchestrator. For more information, see [Add sites to KSYS](/docs/dr-automation-powervs?topic=dr-automation-powervs-con-site-ksys).

    ![The orchestrator page for adding sites, with the primary and secondary sites selected](/images/DRA_Site_Config.svg "Configure sites"){: caption="Configure sites" caption-side="bottom"}{: external download="DRA_Site_Config.svg"}

10. Click **Create New Session**, select the instances that you want to protect, select the **Target Workspace**, and click **Save & Next**. Optionally, set IP mapping, a shared processor pool, Flex Capacity, or a dedicated host for each instance. HA and DR Automation groups the instances into workgroups and moves workgroups between sites, not individual instances. For more information, see [Managing VM sessions](/docs/dr-automation-powervs?topic=dr-automation-powervs-manage-vm-ses).

    ![The orchestrator page for managing virtual machines, with a primary instance mapped to a target workspace in a new workgroup](/images/Manage_VM.svg "Manage VM"){: caption="Manage VM" caption-side="bottom"}{: external download="Manage_VM.svg"}

11. Review the configuration on the **Summary** page, and click **Submit & Deploy**.

12. Run a failover rehearsal to test recovery before you need it. For more information, see [Managing external orchestrator GUI](/docs/dr-automation-powervs?topic=dr-automation-powervs-manage-exter).

13. To fail over to the secondary site, select the workgroup that contains the primary instance, and click **Move WorkGroup**. To move all workgroups at once, use the move site operation. For more information, see [Work group operations](/docs/dr-automation-powervs?topic=dr-automation-powervs-work-group-oper) and [Move site operation](/docs/dr-automation-powervs?topic=dr-automation-powervs-smove-siter).

    ![The orchestrator workgroup page, with the action to move a workgroup selected](/images/LPAR_Failover.svg "Move workgroup"){: caption="Fail over a workgroup" caption-side="bottom"}{: external download="LPAR_Failover.svg"}

14. Check the events in the orchestrator user interface. You can also check the progress in the secondary workspace. For more information, see [Orchestrator events](/docs/dr-automation-powervs?topic=dr-automation-powervs-orch-events).

## Deploying backups with Secure Automated Backup with Compass
{: #deploy-backup}

Use the following steps to protect AIX instances with Secure Automated Backup with Compass. For the full procedure, see [Backup strategies](/docs/power-iaas?topic=power-iaas-backup-strategies).

1. Create an {{site.data.keyword.cloud_notm}} API key with the following permissions:

    - `transit.gateway.edit` for {{site.data.keyword.tg_short}}, in the resource group
    - `is.vpc.vpc.list` and `is.vpc.vpc.read` for VPC Infrastructure, on all resources
    - `is.vpc.vpc.create` for VPC Infrastructure, in the resource group

2. Order [Secure Automated Backup with Compass](https://cloud.ibm.com/catalog/services/secure-automated-backup-with-compass){: external} from the catalog. Choose the single copy or dual copy offering. The automation deploys the backup VPC, the virtual private endpoints, and a local {{site.data.keyword.tg_short}} if one doesn't exist.

3. Attach the {{site.data.keyword.powerSys_notm}} workspace that you want to protect to the {{site.data.keyword.tg_short}}.

4. Download the agent installer, and install the agent on each AIX instance.

5. Configure backup policies and retention in Compass Commander.

## Restoring the AIX operating system from an mksysb image
{: #restore-aix}

These steps cover the operating system only, not application or database file restores.
{: note}

{{site.data.keyword.cloud_notm}} supports several ways to restore the AIX operating system.

1. Save `mksysb` images on a NIM server in the same workspace as the protected instance. A NIM server works the same way as on premises. To protect the NIM server, use the NIM high availability utility and place a secondary NIM server in another zone or region.

2. Save `mksysb` images in {{site.data.keyword.cos_full_notm}}, download them to a newly installed AIX instance, and restore them with the `alt_disk_mksysb` command. This option doesn't need a NIM server, but keep at least one NIM server in the AIX environment.

    1. Install and configure the AWS CLI on the AIX instance:

        - [Install the AWS CLI on AIX](/docs/power-iaas?topic=power-iaas-additional-migration-strategies-power#migration-icos)
        - [Configure the AWS CLI](/docs/cloud-object-storage?topic=cloud-object-storage-aws-cli#aws-cli-config)

    2. Download the `mksysb` image from the bucket. Use the direct endpoint from a PER workspace.

        ```text
        aws s3 cp s3://bucketname/mksysbimage /tmp/mksysbimage --endpoint-url https://s3.direct.eu-de.cloud-object-storage.appdomain.cloud
        ```
        {: codeblock}

        Replace `eu-de` with the region of your bucket.

    3. Restore the `mksysb` image to an empty disk that is the same size as the original `rootvg` disk.

        ```text
        alt_disk_mksysb -m /tmp/mksysbimage -d hdiskX -k
        ```
        {: codeblock}

    4. The `alt_disk_mksysb` command sets the boot list. Restart the instance to boot from the restored disk.

        ```text
        shutdown -Fr
        ```
        {: codeblock}

3. Save `mksysb` images in {{site.data.keyword.cos_full_notm}}, and restore the system by importing a boot image into the workspace. You can't import an `mksysb` image directly. Convert it to an OVA image first. Supported file extensions are `.ova`, `.ova.gz`, `.tar`, `.tar.gz`, `.tgz`, and `.ova.tgz`.

    1. Create an `mksysb` image on AIX. To exclude files that you don't need, list them in `/etc/exclude.rootvg`.

        ```text
        mksysb -e -i -X /install/mksysb/saixmk
        ```
        {: codeblock}

    2. Create an OVA image with the `create_ova` command. The command needs an empty disk that is the same size as the `rootvg` disk, because it restores AIX to create the OVA file. In the following example, `hdiskX` is the empty disk.

        ```text
        nohup create_ova -o /install/ova -d hdiskX -i /install/mksysb/saixmk -t aix &
        ```
        {: codeblock}

    3. Create an {{site.data.keyword.cos_full_notm}} instance and a bucket.
    4. Create service credentials for the instance with HMAC keys enabled. You need them to create a boot image. Assign the Manager role, or an equivalent role, for {{site.data.keyword.cos_full_notm}} in IAM. Note the HMAC access key and secret access key.
    5. Upload the OVA image to the bucket.
    6. In the **Boot images** section of the workspace, use **Import image** to create a boot image from the OVA file.
    7. Attach the boot image volume to a new or existing AIX instance.
    8. Run the `cfgmgr` command on AIX to configure the new boot volume.
    9. Set the boot list to the new disk.
    10. Restart the instance to boot from the restored image.

        ```text
        shutdown -Fr
        ```
        {: codeblock}

## Restoring an AIX instance from an instance snapshot
{: #restore-snapshots}

An instance snapshot saves the state of a set of volumes that are attached to an instance at a specific time. When you restore it, the data reverts to that time. Snapshots stay in the same storage pool as the source volumes, so use them in addition to backups. For more information, see [Snapshots and cloning](/docs/power-iaas?topic=power-iaas-snapshots-cloning).

1. In the workspace, select **Instance snapshots** in the **Storage** section.

2. Create an instance snapshot. Enter a name and select the instance. To restore AIX with all its data, select all the volumes of the instance. To capture and restore only the operating system, select only the boot volume. Quiesce the applications first, or stop the instance if you aren't sure.

3. To restore, stop the instance. Then click the snapshot name, and select **Actions** > **Restore**. The restore overwrites all the selected volumes of the instance with the snapshot data.

4. After the restore completes, start the instance.
