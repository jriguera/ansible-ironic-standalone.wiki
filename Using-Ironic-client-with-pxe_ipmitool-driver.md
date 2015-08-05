**pxe-ipmitool** is the default driver. It uses IPMI to control the power state 
of the baremetal servers, first of all, it issues the baremetal server to re-boot
using PXE network, then it creates the PXE configuration on the PXE server (in
this case Dnsmasq) on the *ironic_pxe_tftp_root* folder. After these steps 
Ironic keeps waiting for the server to boot up and run the ramdisk image ...
To sum up:

1. Ironic reboots the server by issuing IPMI commands (using ipmitool) 
   to boot from the network using PXE.
2. It creates the PXE boot configuration for the target baremetal server on 
   the Ironic-Conductor host: ramdisk, kernel and other boot parameters, using 
   the *deploy_ramdisk* and *deploy_kernel* images.
3. Ironic-Conductor keeps waiting for the ramdisk operating system to boot.
4. When the ramdisk kernel is running, it notifies Ironic and also exposes 
   the first hardisk (``ironic/ironic_pxe_disk_devices``) using the TGT iSCSI 
   framework to the Ironic-Conductor.
5. Using local commands on the iSCSI target attached to the Ironic-Conductor
   host, the driver creates de partition schema and dumps the image on the 
   disk target. Also, if a Config-Drive was provided, Ironic will create another
   partition with a especial label to save that information.
6. When the dump is done, it notifies the ramdisk/kernel operating system
   to run grub (only if it was a whole disk image) and to reboot the server. 
7. Ironic-Conductor changes the PXE boot configuration on the hosts to boot 
   the baremetal server using the kernel/ramdisk provided (if it not a whole
   disk image) or to boot directly for the first disk (using ``local`` 
   parameter).
8. When the local operating system boots on the node, due to the use of
   Cloud-Init with Config-Drive support, it scans all the partitions to try
   to find and apply its configuration.

The diagram below illustrates the process:

![Ironic pxe deploy sequence](https://github.com/jriguera/ansible-ironic-standalone/blob/master/doc/ironic-sequence-pxe-deploy.png)

This driver has some limitations:

* It is not able to create complex disk partitions. The partition scheme is 
  hardcoded in the driver. There are some parameters to control the size or
  which partitions to create (for example, ephemeral partitions). It is not 
  possible to setup LVM/Sofware-RAID, although that is out of the Ironic scope.
* It has problems to deploy whole image files on the baremetal host. For
  example, if the image is for a whole disk, it cannot find out the UUID of
  the root device to setup PXE to boot from that device. 
* The host running Ironic-Conductor has to have installed all the needed 
  programs: issci, parted, dd, ... to operate directly on the target disk.


Create images to use with *pxe_ipmitool*
----------------------------------------

The image creation process can be fully automated by using ``disk-image-create``
from [Image building tools for OpenStack](https://github.com/openstack/diskimage-builder);
for example, to create a new Ubuntu image with Config-Drive support, just type:

```shell
  # Create the image to deploy on disk (with Config-Drive support)
  DIB_CLOUD_INIT_DATASOURCES="ConfigDrive, OpenStack" \
     disk-image-create ubuntu baremetal dhcp-all-interfaces -o ubuntu
```

Note the variable *DIB_CLOUD_INIT_DATASOURCES* which issues ``disk-image-create``
to include the Config-Drive provider of Cloud-Init. Also, note all the 
parameters of the program: ``ubuntu``, ``baremetal``, ``dhcp-all-interfaces``;
those are known as [*elements*](https://github.com/openstack/diskimage-builder/tree/master/elements)
and you can include a lot of them. Of course, there are some elements mutually 
exclusive, for example ``ubuntu`` vs ``centos7``. Element ``baremetal`` is 
needed to get the ramdisk and kernel files that Ironic needs to boot the image 
once it is installed, so 3 files will appear after run the command: the image 
``ubuntu.qcow2``, the kernel ``ubuntu.vmlinuz`` and the ramdisk ``ubuntu.initrd``.

In the same way, to create a deploy ramdisk image, just type:

```shell
  ramdisk-image-create ubuntu deploy-ironic -o ubuntu-deploy-ramdisk
```

It will create a ramdisk image file ``ubuntu-deploy-ramdisk.initramfs`` and a 
kernel ``ubuntu-deploy-ramdisk.kernel``.

To operate with those images, copy all the generated files to the folder 
``/var/lib/ironic/http/deploy/`` (have a look at ``ironic/ironic_pxe_images_path``) 
on the Ironic server.


### Operation
 
Let's see how to use the *pxe_ipmitool* driver to deploy a new baremetal
server. First of all, we have to define it by choosing a name and by
defining the IPMI settings

```shell
# UUID of the chassis defined above
CHASSIS=1eb3951f-2406-4cf1-b4a1-115e90a65480
# Name of the new server
NAME=test1
# MAC address for PXE
MAC=00:25:90:8f:51:a0
# IPMI ip with (ADMIN/ADMIN as user/password)
IPMI=10.0.0.2
# Define the new server on the chassis using the driver pxe_ipmitool
ironic node-create -c $CHASSIS -n $NAME -d pxe_ipmitool \
      -i ipmi_address=$IPMI -i ipmi_username=ADMIN -i ipmi_password=ADMIN \
      -i deploy_kernel=file:///var/lib/ironic/http/deploy/ubuntu-deploy-ramdisk.kernel \
      -i deploy_ramdisk=file:///var/lib/ironic/http/deploy/ubuntu-deploy-ramdisk.initramfs
+--------------+-----------------------------------------------------------------------------------+
| Property     | Value                                                                             |
+--------------+-----------------------------------------------------------------------------------+
| uuid         | 7cefe9c2-031e-4160-b42e-6a7035a7873b                                              |
| driver_info  | {u'deploy_kernel': u'file:///var/lib/ironic/images/ubuntu-deploy-ramdisk.kernel', |
|              | u'ipmi_address': u'10.0.0.2', u'ipmi_username': u'ADMIN',                         |
|              | u'ipmi_password': u'******', u'deploy_ramdisk': u'file:///var/lib/ironic          |
|              | /images/ubuntu-deploy-ramdisk.initramfs'}                                         |
| extra        | {}                                                                                |
| driver       | pxe_ipmitool                                                                      |
| chassis_uuid | 1eb3951f-2406-4cf1-b4a1-115e90a65480                                              |
| properties   | {}                                                                                |
| name         | test1                                                                             |
+--------------+-----------------------------------------------------------------------------------+
# Get the UUID of the new node
UUID=$(ironic node-list | awk "/$NAME/ { print \$2 }")
# Define the port: the link between the MAC and the server
ironic port-create -n $UUID -a $MAC
+-----------+--------------------------------------+
| Property  | Value                                |
+-----------+--------------------------------------+
| node_uuid | 7cefe9c2-031e-4160-b42e-6a7035a7873b |
| extra     | {}                                   |
| uuid      | 324a4602-8cec-47d7-b496-241c081cbcee |
| address   | 00:25:90:8f:51:a0                    |
+-----------+--------------------------------------+
```

Now it's time to define the final image to install on the baremetal host:

```shell
# Ironic needs the checksum of the image
MD5=$(md5sum /var/lib/ironic/http/images/ubuntu.qcow2 | cut -d' ' -f 1)
# Define the image to install on the server
ironic node-update $UUID add \
       instance_info/image_source=file:///var/lib/ironic/http/images/ubuntu.qcow2 \
       instance_info/kernel=file:///var/lib/ironic/http/images/ubuntu.vmlinuz \
       instance_info/ramdisk=file:///var/lib/ironic/http/images/ubuntu.initrd \
       instance_info/root_gb=10 \
       instance_info/image_checksum=$MD5
+------------------------+------------------------------------------------------------------------+
| Property               | Value                                                                  |
+------------------------+------------------------------------------------------------------------+
| target_power_state     | None                                                                   |
| extra                  | {}                                                                     |
| last_error             | None                                                                   |
| updated_at             | 2015-05-28T12:53:23+00:00                                              |
| maintenance_reason     | None                                                                   |
| provision_state        | available                                                              |
| uuid                   | 7cefe9c2-031e-4160-b42e-6a7035a7873b                                   |
| console_enabled        | False                                                                  |
| target_provision_state | None                                                                   |
| maintenance            | False                                                                  |
| inspection_started_at  | None                                                                   |
| inspection_finished_at | None                                                                   |
| power_state            | power off                                                              |
| driver                 | pxe_ipmitool                                                           |
| reservation            | None                                                                   |
| properties             | {}                                                                     |
| instance_uuid          | None                                                                   |
| name                   | test1                                                                  |
| driver_info            | {u'ipmi_password': u'******', u'ipmi_address': u'10.0.0.2',            |
|                        | u'ipmi_username': u'ADMIN', u'deploy_kernel': u'file:///var/lib/ironic |
|                        | /images/ubuntu-deploy-ramdisk.kernel', u'deploy_ramdisk': u'file:///va |
|                        | r/lib/ironic/images/ubuntu-deploy-ramdisk.initramfs'}                  |
| created_at             | 2015-05-28T12:52:23+00:00                                              |
| driver_internal_info   | {}                                                                     |
| chassis_uuid           | 1eb3951f-2406-4cf1-b4a1-115e90a65480                                   |
| instance_info          | {u'ramdisk': u'file:///var/lib/ironic/images/ubuntu.initrd',           |
|                        | u'kernel': u'file:///var/lib/ironic/images/ubuntu.vmlinuz',            |
|                        | u'root_gb': 10, u'image_source': u'file:///var/lib/ironic/images/      |
|                        | ubuntu.qcow2', u'image_checksum': u'a2b651231f7cdd5fc45a3ce961b2b2da'} |
+------------------------+------------------------------------------------------------------------+
# Validate the node parameters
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

Remember you can define more parameters on the node: swap space, ephemeral
size and format, etc. In this example, the console is failing because the 
hardware that we are using does not support remote console, if your hardware 
supports that, you can define the UDP port using *ipmi_terminal_port* and by
issuing a command you could get a link to see the remote console (in the
current implementation it uses internally ``shellinabox`` program).

At this time you have to provide to the node the provisioning configuration by 
using Config-Drive provider for Cloud-Init. The Ironic client needs a parameter 
pointing to a folder with all Cloud-Drive structure, then it will pack those 
files and write them in the step 5 (after creating the partitions and dump the 
final image on the baremetal host). Have a look here 
https://github.com/jriguera/ansible-ironic-standalone/wiki/Cloud-Init-and-Config-Drive
to see how to create the Config-Drive.

Ironic will assume that the image is not a whole disk image 
``'is_whole_disk_image == False'`` (property on *driver_internal_info*) because 
there are a kernel and a ramdisk parameters defined. That is not a problem, 
because the images were created using the Image building tools for OpenStack and 
those are not whole disk images. If you want to deploy whole disk images, is
better using the ``agent_ipmitool`` driver.


----------------------------------------------------------------------------------
Ironic PXE deploy sequence image from https://journal.paul.querna.org/articles/2014/07/02/putting-teeth-in-our-public-cloud/