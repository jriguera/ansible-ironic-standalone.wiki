This is a quick guide about how to create images manually instead of 
using https://github.com/openstack/diskimage-builder . The reasons
for not to use the automatic tools for image creation are:

 * Use whole disk images to deploy on a physical server. This is
   useful if you want to use LVM or software RAID ... or other
   operating systems like Windows.
 * Because of the previous point, use of the *agent_ipmitool*.
   Currently (Kilo release) this driver only supports whole disk
   Images.

Please have a look here: http://docs.openstack.org/image-guide/content/ch_creating_images_manually.html

To see an automatic method go to: https://github.com/jriguera/packer-ironic-images
This file is kept just for reference.

Process
-------

These are all the steps you have to follow on a Ubuntu host to create 
an Ubuntu qcow2 image ready to deploy on a baremetal server using 
`agent_ipmitool` driver on Ironic-Conductor

```shell
# Install the required packages
sudo apt-get install qemu-utils virtinst virt-viewer libguestfs-tools \
             qemu-kvm qemu-system libvirt-bin bridge-utils virt-manager

# Your user should be part of the libvirtd group to manage vms
sudo adduser $USER libvirtd
sudo adduser $USER kvm
# change the current group ID during this session.
newgrp libvirtd
newgrp kvm

# Check if everything is working:
virsh -c qemu:///system list

# See: http://docs.openstack.org/image-guide/content/ubuntu-image.html
# Download the ubuntu iso
wget http://archive.ubuntu.com/ubuntu/dists/trusty/main/installer-amd64/current/images/netboot/mini.iso -O /tmp/mini.iso

# Create the disk
qemu-img create -f qcow2 /tmp/trusty.qcow2 10G

virt-install --virt-type kvm --name trusty \
    --ram 1024 \
    --cdrom=/tmp/mini.iso \
    --disk /tmp/trusty.qcow2,format=qcow2 \
    --network network=default \
    --graphics vnc,listen=0.0.0.0 \
    --noautoconsole \
    --os-type=linux \
    --os-variant=ubuntutrusty

# Type virt-manager to open the console (using vnc) ...
virt-manager

# Installation parameters within the console:
#Hostname=ubuntu
#Domain=(empty)
#User/password=ubuntu/ubuntu
#Disk=Create a sda1 partition for LVM PV  (See note!)
#Setup LVM VG with these LVs: root=4G, home=1G, var=3G, swap=1G

# There is a known bug in Ubuntu 14.04; when you select "Continue", 
# the virtual machine will shut down, even though it says it will 
# reboot. To remove the (virtual) CDRom (after the installation)
virsh start trusty --paused
virsh attach-disk --type cdrom --mode readonly trusty "" hdc
virsh resume trusty

# Login with ubuntu/ubuntu on the console again:
sudo apt-get install ssh cloud-init cloud-initramfs-growroot

# To reconfigure cloud-init (user, metadata services ...)
# If the image is going to be deployed with Ironic, the "Openstack 
# native metadata service" is not needed, but if it is for Nova 
# deployments you have to enable it. Ofc, if you do not want to 
# waste time o boot (and wait for timeouts) you should disable all 
# services except ConfigDrive.
sudo dpkg-reconfigure cloud-init

# Shutdown the vm
sudo halt

# Back again to the main host. There is a utility called virt-sysprep, 
# which performs various cleanup tasks such as removing the MAC 
# address references, logs, history, ....
virt-sysprep -d trusty
# Depending on the version (and if you are using LVM) maybe you have
# to skip the process of cleaning LVM PV UUID (is not really important,
# unless you want to share physical disks between servers). 
virt-sysprep --enable \
    abrt-data,bash-history,blkid-tab,crash-data,cron-spool,dhcp-client-state, \
    dhcp-server-state,flag-reconfiguration,hostname,logfiles,machine-id, \
    mail-spool,net-hostname,net-hwaddr,pacct-log,package-manager-cache, \
    pam-data,random-seed,ssh-hostkeys,ssh-userdir,tmp-files, \
    udev-persistent-net,user-account,utmp \
    -d trusty

# Undefine the libvirt domain and done!
virsh undefine trusty
```

Keeping in mind
---------------

When the *agent_ipmitool* Ironic-Conductor drive deploys Config-Drive 
data, [it uses this shell script to determine the last partition](https://github.com/openstack/ironic-python-agent/blob/master/ironic_python_agent/shell/copy_configdrive_to_disk.sh):

```shell
# Check for preexisting partition for configdrive
EXISTING_PARTITION=`/sbin/blkid -l -o device $DEVICE -t LABEL=config-2`
if [[ $? == 0 ]]; then
  log "Existing configdrive found on ${DEVICE} at ${EXISTING_PARTITION}"
  ISO_PARTITION=$EXISTING_PARTITION
else
  # Create small partition at the end of the device
  log "Adding configdrive partition to $DEVICE"
  parted -a optimal -s -- $DEVICE mkpart primary ext2 -64MiB -0 || fail "creating configdrive on ${DEVICE}"

  # Find partition we just created
  # Dump all partitions, ignore empty ones, then get the last partition ID
  ISO_PARTITION=`sfdisk --dump $DEVICE | grep -v ' 0,' | tail -n1 | awk '{print $1}'` || fail "finding ISO partition created on ${DEVICE}"
fi
```

That means that if it has not found a partition with the label **config-2**.
it will create a small (64Mb) primary partition at the end of the device. 
Depending of your partition schema (if it not ordered) it can override your
data. That happens when you select automatic partition when installing 
Ubuntu (on the *qcow2* image), in that situation Ubuntu installer creates 
a *sda1* partition for `/boot` and a extended partition *sda5* as PV for 
the rest of the LVs/FS, this is the structure of the qcow2 image disk:

```
# fdisk -l /dev/nbd0          # <- device poiting to image.qcow2

Disk /dev/nbd0: 10.7 GB, 10737418240 bytes
255 heads, 63 sectors/track, 1305 cylinders, total 20971520 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x000c475b

     Device Boot      Start         End      Blocks   Id  System
/dev/nbd0p1   *        2048      499711      248832   83  Linux
/dev/nbd0p2          501758    20969471    10233857    5  Extended
/dev/nbd0p5          501760    20969471    10233856   8e  Linux LVM
```

When is image is dumped on the physical disk, [copy_configdrive_to_disk.sh](https://github.com/openstack/ironic-python-agent/blob/master/ironic_python_agent/shell/copy_configdrive_to_disk.sh)
will overwrite the partition *sda5*, so be careful.
