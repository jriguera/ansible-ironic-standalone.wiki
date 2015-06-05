IPA stands for Ironic Python Agent and is managed with the **agent-ipmitool** 
driver. It uses IPMI to control the power state of the baremetal server in the 
same way as the *pxe-ipmitool* driver. First of all, have a look on the official
wiki https://wiki.openstack.org/wiki/Ironic-python-agent .

The process is:

1. Ironic reboots the server by issuing ipmi commands (using ipmitool) 
   to boot from the network using PXE.
2. It creates the PXE boot configuration for the target baremetal server on 
   the Ironic-Conductor host: ramdisk, kernel and other boot parameters, using 
   the *deploy_ramdisk* and *deploy_kernel* images.
3. Ironic-Conductor keeps waiting for the ramdisk operating system and running
   the Ironic Python Agent, IPA.
4. When the ramdisk kernel is running, it notifies Ironic-API and it keeps
   waiting for the driver information.
5. Ironic-API sends all the required actions and the image URL to IPA. After
   writing the image, if a Config-Drive was provided, IPA will create another
   partition with a especial label to save that information.
6. When the dump is done, it will reboot the server and notify Ironic. 
7. Ironic-Conductor changes the PXE boot configuration order via IPMI to boot 
   to issue the baremetal server booting directly for the first disk.
8. When the local operating system boots on the node, due to the use of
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
the baremetal hosts. In this case, by default, the PXE server should provide 
always the IPA (Coreos) ramdisk/kernel images, in that way the baremetal servers 
will boot using the IPA and they will contact with Ironic to inform it about the 
new baremetal hosts, then the user can perform actions against each one, 
without having to define it. But in the following examples we are not going to 
use that approach, we are going to define the baremetal host manually.


## Process



---------------------------------------------------------------------------------------
Ironic IPA deploy sequence image from https://journal.paul.querna.org/articles/2014/07/02/putting-teeth-in-our-public-cloud/
