IPA stands for Ironic Python Agent and is managed with the **agent-ipmitool** 
driver. It uses IPMI to control the power state of the baremetal server in the 
same way as the *pxe-ipmitool* driver. First of all, have a look on the official
wiki https://wiki.openstack.org/wiki/Ironic-python-agent .

The process is:

0. Optionally, a user can define the server manually, then Ironic will reboot 
   the server by launching IPMI commands (but, still, the user will have to 
   change the boot order to PXE manually, or by using Ironic with 
   *node-set-boot-device* command). Defining the server means creating the
   PXE boot configuration for the target baremetal server on the Ironic-Conductor 
   host: ramdisk, kernel and other boot parameters, using the *deploy_ramdisk* 
   and *deploy_kernel* images. Otherwise, you can setup the PXE server to always
   offer the ramdisk kernel to all discovered servers, then Ironic 
   will discover the new baremetal server and it will be ready to use.
1. The server boots using PXE protocol and loads the ramdisk kernel with the IPA,
   it notifies Ironic-API and it keeps waiting for the driver information.
2. Ironic-API sends all the required actions and the image URL to IPA. After
   writing the image, if a Config-Drive was provided, IPA will create another
   partition with a especial label to save that information.
3. When the dump is done, it will reboot the server and notify Ironic. 
4. Ironic-Conductor changes the PXE boot configuration order via IPMI to boot 
   to issue the baremetal server booting directly for the first disk.
5. When the local operating system boots on the node, due to the use of
   Cloud-Init with Config-Drive support, it scans all the partitions to try
   to find and apply its configuration.

The diagram below illustrates the process:

![Ironic pxe deploy sequence](https://github.com/jriguera/ansible-ironic-standalone/blob/master/doc/ironic-sequence-ipa-deploy.png)

Currently, the "limitations" are:

  * IPA is not able to create partitions, at this time (Kilo release) is only 
    capable of dump whole disk images ...
  * Because it is running on the destination server, the images should be 
    accesible using HTTP (big difference with *pxe_ipmitool* because all
    commands run directly on the host instead of exporting the disk).
  * It requires a special ramdisk image, so it is not possible to use the deploy
    images created for the *pxe_ipmitool* driver. Currently there are some 
    images based on [Coreos directly to use](https://github.com/openstack/ironic-python-agent/tree/master/imagebuild/coreos) ready to use.


But, those limitations are only apparent, because of the IPA architecture and
philosophy, it will be able to control and perform a lot of actions like:

  * Update firmware
  * Configure RAID
  * Erase disks
  * Reset IPMI
  * Hardware inventory
  * ...

It acts like a small server waiting for commands from Ironic using an extensible 
API for the actions on the hardware. As you can imagine this approach is better 
than other drivers which only exports the disks.

Other important difference is the way that the deploy image is available to
the baremetal hosts. In the first step, by default, the PXE server should provide 
always the IPA (Coreos) ramdisk/kernel images, in that way the baremetal servers 
will boot using the IPA and they will contact with Ironic to inform it about the 
new baremetal hosts, then the user can perform actions against each one, 
without having to define it. But in the following examples we are not going to 
use that approach, we are going to define the baremetal host manually.


## Process

Lets see how to deploy a server using ironic. To do that we are going to define 
those variables:

```shell
# Ironic client variables
export IRONIC_URL=http://IRONIC-API-SERVER:6385/
export OS_AUTH_TOKEN=" "

# Baremetal server variables
NAME=test1
# PXE NIC address
MAC=00:25:90:8f:51:a0
# IPMI address, we asume ADMIN/ADMIN as user/password 
IPMI=10.0.1.100
# UUID of the chassis (optinal, remove the references in the commands)
CHASSIS=0cdaf66c-3d51-40fa-ba00-57dfdc9e5666
```

Now is possible to define the new host in Ironic. In this case we are going 
to deploy Ubuntu on a server using [Config-Drive](https://github.com/jriguera/ansible-ironic-standalone/wiki/Cloud-Init-and-Config-Drive) to pass the host configuration.

```shell
# Define the new baremetal host
ironic node-create -c $CHASSIS -n $NAME 
       -d agent_ipmitool \
       -i ipmi_address=$IPMI \
       -i ipmi_username=ADMIN \
       -i ipmi_password=ADMIN \
       -i deploy_kernel=file:///var/lib/ironic/http/deploy/coreos_production_pxe.vmlinuz \
       -i deploy_ramdisk=file:///var/lib/ironic/http/deploy/coreos_production_pxe_image-oem.cpio.gz
+--------------+-----------------------------------------------------------------+
| Property     | Value                                                           |
+--------------+-----------------------------------------------------------------+
| uuid         | 8898d0d0-5561-4fee-954b-7f22e6e3a0f7                            |
| driver_info  | {u'deploy_kernel':                                              |
|              | u'file:///var/lib/ironic/images/coreos_production_pxe.vmlinuz', |
|              | u'ipmi_address': u'10.0.1.100', u'ipmi_username': u'ADMIN',     |
|              | u'ipmi_password': u'******', u'deploy_ramdisk':                 |
|              | u'file:///var/lib/ironic/images/coreos_production_pxe_image-    |
|              | oem.cpio.gz'}                                                   |
| extra        | {}                                                              |
| driver       | agent_ipmitool                                                  |
| chassis_uuid | 0cdaf66c-3d51-40fa-ba00-57dfdc9e5666                            |
| properties   | {}                                                              |
| name         | test1                                                           |
+--------------+-----------------------------------------------------------------+
# Get the UUID of the new node
UUID=$(ironic node-list | awk "/$NAME/ { print \$2 }")
# Define the a port: a link between the MAC and the baremetal node for PXE booting
ironic port-create -n $UUID -a $MAC
+-----------+--------------------------------------+
| Property  | Value                                |
+-----------+--------------------------------------+
| node_uuid | 8898d0d0-5561-4fee-954b-7f22e6e3a0f7 |
| extra     | {}                                   |
| uuid      | a81c60d1-dee8-472b-8d2f-549309547112 |
| address   | 00:25:90:8f:51:a0                    |
+-----------+--------------------------------------+
```
Note that the file references are on the Ironic server, not on 
the client, because those images are going to be used for PXE.

To see all available images, go to: http://IRONIC-API-SERVER:80/

```shell
# Ironic needs the MD5 checksum of the image to check that it is not corrupted during the copy process
MD5=45e1ecce11c3c7d6e40baba8e91eadef
# Define the final image to deploy on the server
ironic node-update $UUID  add instance_info/image_source=http://xx.xxx.xx.xxx/images/trusty.qcow2 instance_info/image_checksum=$MD5
+------------------------+------------------------------------------------------------------+
| Property               | Value                                                            |
+------------------------+------------------------------------------------------------------+
| target_power_state     | None                                                             |
| extra                  | {}                                                               |
| last_error             | None                                                             |
| updated_at             | 2015-06-05T12:04:38+00:00                                        |
| maintenance_reason     | None                                                             |
| provision_state        | available                                                        |
| uuid                   | 8898d0d0-5561-4fee-954b-7f22e6e3a0f7                             |
| console_enabled        | False                                                            |
| target_provision_state | None                                                             |
| maintenance            | False                                                            |
| inspection_started_at  | None                                                             |
| inspection_finished_at | None                                                             |
| power_state            | power off                                                        |
| driver                 | agent_ipmitool                                                   |
| reservation            | None                                                             |
| properties             | {}                                                               |
| instance_uuid          | None                                                             |
| name                   | test1                                                            |
| driver_info            | {u'ipmi_password': u'******', u'ipmi_address': u'10.0.1.100',    |
|                        | u'ipmi_username': u'ADMIN', u'deploy_kernel':                    |
|                        | u'file:///var/lib/ironic/images/coreos_production_pxe.vmlinuz',  |
|                        | u'deploy_ramdisk': u'file:///var/lib/ironic/images               |
|                        | /coreos_production_pxe_image-oem.cpio.gz'}                       |
| created_at             | 2015-06-05T11:54:14+00:00                                        |
| driver_internal_info   | {}                                                               |
| chassis_uuid           | 0cdaf66c-3d51-40fa-ba00-57dfdc9e5666                             |
| instance_info          | {u'image_source': u'http://xx.xxx.xx.xxx/trusty.qcow2',          |
|                        | u'image_checksum': u'45e1ecce11c3c7d6e40baba8e91eadef'}          |
+------------------------+------------------------------------------------------------------+
```

Now is time to validate the node:

```shell
# Validate the node
ironic node-validate $UUID
+------------+--------+---------------------------------------------------------------+
| Interface  | Result | Reason                                                        |
+------------+--------+---------------------------------------------------------------+
| console    | False  | Missing 'ipmi_terminal_port' parameter in node's driver_info. |
| deploy     | True   |                                                               |
| inspect    | None   | not supported                                                 |
| management | True   |                                                               |
| power      | True   |                                                               |
+------------+--------+---------------------------------------------------------------+
```

Node validation is just a process to check that the node has defined all the variables 
for all the steps (and also if the images are available). In this case it complains about 
a missing parameter for the console, but unfortunately our hardware does not support 
console over UDP (*ipmi_terminal_port*). Also, the IPA deploy image has no inspect 
support, so hardware inspection is not available (for the moment).

To deploy the node using Config-Drive folder (see 
[here](https://github.com/jriguera/ansible-ironic-standalone/wiki/Cloud-Init-and-Config-Drive) 
how to create it):

```shell
ironic node-set-provision-state --config-drive /tmp/$NAME $NAME active
ironic node-list 
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| UUID                                 | Name  | Instance UUID | Power State | Provisioning State | Maintenance |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| 8898d0d0-5561-4fee-954b-7f22e6e3a0f7 | test1 | None          | power off   | deploying          | False       |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
# After a while, the node will be on and Ironic will be waiting for the IPA
ironic node-list 
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| UUID                                 | Name  | Instance UUID | Power State | Provisioning State | Maintenance |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| 8898d0d0-5561-4fee-954b-7f22e6e3a0f7 | test1 | None          | power on    | wait call-back     | False       |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
```

After a couple of minutes the baremetal host is going to be available and active:

```shell
ironic node-list
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| UUID                                 | Name  | Instance UUID | Power State | Provisioning State | Maintenance |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| 8898d0d0-5561-4fee-954b-7f22e6e3a0f7 | test1 | None          | power on    | active             | False       |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
# To see all the details:
ironic node-show test1
+------------------------+--------------------------------------------------------------------------+
| Property               | Value                                                                    |
+------------------------+--------------------------------------------------------------------------+
| target_power_state     | None                                                                     |
| extra                  | {}                                                                       |
| last_error             | None                                                                     |
| updated_at             | 2015-06-05T12:19:15+00:00                                                |
| maintenance_reason     | None                                                                     |
| provision_state        | wait call-back                                                           |
| uuid                   | 8898d0d0-5561-4fee-954b-7f22e6e3a0f7                                     |
| console_enabled        | False                                                                    |
| target_provision_state | active                                                                   |
| maintenance            | False                                                                    |
| inspection_started_at  | None                                                                     |
| inspection_finished_at | None                                                                     |
| power_state            | power on                                                                 |
| driver                 | agent_ipmitool                                                           |
| reservation            | None                                                                     |
| properties             | {}                                                                       |
| instance_uuid          | None                                                                     |
| name                   | test1                                                                    |
| driver_info            | {u'ipmi_password': u'******', u'ipmi_address': u'10.0.1.100',            |
|                        | u'ipmi_username': u'ADMIN', u'deploy_kernel':                            |
|                        | u'file:///var/lib/ironic/images/coreos_production_pxe.vmlinuz',          |
|                        | u'deploy_ramdisk': u'file:///var/lib/ironic/images                       |
|                        | /coreos_production_pxe_image-oem.cpio.gz'}                               |
| created_at             | 2015-06-05T11:54:14+00:00                                                |
| driver_internal_info   | {u'is_whole_disk_image': True}                                           |
| chassis_uuid           | 0cdaf66c-3d51-40fa-ba00-57dfdc9e5666                                     |
| instance_info          | {u'image_checksum': u'45e1ecce11c3c7d6e40baba8e91eadef', u'image_url':   |
|                        | u'http://xx.xxx.xx.xxx/images/trusty.qcow2', u'configdrive': u'H4sICJqTc |

...

|                        | AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADwl+n/AK6TUGsA |
|                        | AAYA', u'image_source': u'http://xx.xxx.xx.xxx/images/trusty.qcow2'}     |
+------------------------+--------------------------------------------------------------------------+
```

So, now the node has been deployed, by using the ip address 
you have specified on the Config-Drive configuration and the ssh-key 
you should also have provided, be able to login in the server!

Time to do more interesting things:

```shell
# Asking ironic for the boot devices supported on the baremetal host
ironic node-get-supported-boot-devices test1
+------------------------+------------------------------+
| Property               | Value                        |
+------------------------+------------------------------+
| supported_boot_devices | pxe, disk, cdrom, bios, safe |
+------------------------+------------------------------+


# Seeing which ports are linked to the server
ironic node-port-list test1
+--------------------------------------+-------------------+
| UUID                                 | Address           |
+--------------------------------------+-------------------+
| 324a4602-8cec-47d7-b496-241c081cbcee | 00:25:90:8f:51:a0 |
+--------------------------------------+-------------------+


# Power off the server
ironic node-set-power-state test1 off
ironic node-list
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| UUID                                 | Name  | Instance UUID | Power State | Provisioning State | Maintenance |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| 8898d0d0-5561-4fee-954b-7f22e6e3a0f7 | test1 | None          | power off   | active             | False       |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+


# Getting the current boot device
ironic node-get-boot-device test1
+-------------+-------+
| Property    | Value |
+-------------+-------+
| boot_device | pxe   |
| persistent  | True  |
+-------------+-------+
# Change the boot device in order to not depend on the Ironic PXE host
ironic node-set-boot-device test1 disk --persistent
ironic node-get-boot-device test1
+-------------+-------+
| Property    | Value |
+-------------+-------+
| boot_device | disk  |
| persistent  | True  |
+-------------+-------+
# And with the setting boot_device == disk, tell ironic to rebuild the 
# baremetal host ...
ironic node-set-provision-state test1 rebuild
# When the node becomes active again (after finished the re-deployment), 
# ironic will put again the previous boot device (in between it changed 
# to PXE to redeploy the node)
ironic node-get-boot-device test1
+-------------+-------+
| Property    | Value |
+-------------+-------+
| boot_device | disk  |
| persistent  | True  |
+-------------+-------+


# Putting the server on maintenance mode
ironic node-set-maintenance test1 on --reason "changing disk"
ironic node-list
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| UUID                                 | Name  | Instance UUID | Power State | Provisioning State | Maintenance |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| 8898d0d0-5561-4fee-954b-7f22e6e3a0f7 | test1 | None          | power on    | active             | True        |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
ironic node-show test1 | grep maintenance
| maintenance_reason     | changing disk                                                            |
| maintenance            | True                                                                     |
# With a host in maintenance mode, ironic is going to refuse changing the 
# provisioning state and it is not going to sync the power state of 
# the server!!!!!!
ironic node-set-provision-state test1 rebuild
The provisioning operation can't be performed on node 7cefe9c2-031e-4160-b42e-6a7035a7873b because it's in maintenance mode. (HTTP 400)


# Be carerul going to DELETE provisining state!!!! It is going 
# to wipe the entire disk and it can take ages!!!
ironic node-set-provision-state test1 deleted
ironic node-list
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| UUID                                 | Name  | Instance UUID | Power State | Provisioning State | Maintenance |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+
| 8898d0d0-5561-4fee-954b-7f22e6e3a0f7 | test1 | None          | power on    | cleaning           | True        |
+--------------------------------------+-------+---------------+-------------+--------------------+-------------+


# And finally, delete the node
ironic node-delete test1
Node 8898d0d0-5561-4fee-954b-7f22e6e3a0f7 can't be deleted because it's not powered off (HTTP 409)
# It is not possible to delete a node which is power on!!!
ironic node-set-power-state test1 off
ironic node-delete test1
Deleted node test1
```

---------------------------------------------------------------------------------------
Ironic IPA deploy sequence image from https://journal.paul.querna.org/articles/2014/07/02/putting-teeth-in-our-public-cloud/
