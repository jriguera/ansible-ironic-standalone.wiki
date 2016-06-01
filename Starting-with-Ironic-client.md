This section shows how to use Ironic from a client prespective, by using 
the Ironic command line client and the server deployed using the Ansible 
playbook/roles provided. If you want to run the Ironic client on the server,
please install the latest *python-ironicclient* package (use at least version 0.5.0).
At the time of this writing, it is not availabe on the official repo, so you
have to install it using pip:

```shell
sudo apt-get install python-pip
sudo pip install python-ironicclient
```

Now we can see how the client works, but first we have to define the URL of the 
Ironic-API server where the client needs connect to, the best way is do it by
using environment variables:

```shell
  export IRONIC_URL=http://localhost:6385/
  export OS_AUTH_TOKEN=" "
```

Because there is no Identity service running (*keystone*) the variable 
OS_AUTH_TOKEN contains a fake token to allow ironic client to operate,
so let's list the available drivers:

```shell
ironic driver-list
+---------------------+----------------+
| Supported driver(s) | Active host(s) |
+---------------------+----------------+
| agent_ipmitool      | ironic         |
| pxe_ipmitool        | ironic         |
+---------------------+----------------+
```

There are two available drivers which are explained below, but first let's see 
how to create a chassis:

```shell
ironic chassis-create -d "My test chassis" -e location=dogo -e env=test
+-------------+-----------------------------------------+
| Property    | Value                                   |
+-------------+-----------------------------------------+
| uuid        | 1eb3951f-2406-4cf1-b4a1-115e90a65480    |
| description | My test chassis                         |
| extra       | {u'location': u'dogo', u'env': u'test'} |
+-------------+-----------------------------------------+
ironic chassis-list
+--------------------------------------+-------------------+
| UUID                                 | Description       |
+--------------------------------------+-------------------+
| 1eb3951f-2406-4cf1-b4a1-115e90a65480 | My test chassis   |
+--------------------------------------+-------------------+
```

A chassis is a logical composition of baremetal servers and you can define and 
assign some variables to it. As we know now that the infrastructure is working 
properly, it is time to review the Ironic object model:

![Ironic Model](https://github.com/jriguera/ansible-ironic-standalone/blob/master/doc/ironic-model.jpg)

There are Chassis, Nodes, Drivers and Ports. Nodes can be part of one Chassis,
a Node has Drivers and Ports. A port is an object to associate one or more
MAC addresses to a Node (for PXE booting in this case).


Ironic-Conductor drivers
------------------------

In this implementation, assuming the default settings defined in the playbook, 
two Ironic-Conductor drivers are enabled: **pxe_ipmitool** and **agent_ipmitool**. 
Both drivers use two kind of images: a *deploy_ramdisk* image as first image to 
boot the baremetal server and a final *image* to install the operating system 
on it. Ironic issues the baremetal server to boot with the *deploy_ramdisk* image 
and it is in charge of installing the final *image* on the server. The difference 
between those drivers is in the way they use the ramdisk image ...


--------------------------------------------------------------------------------

Ironic Objects Model Image taken from the 18th page of http://www.slideshare.net/enigmadragon/ironic
