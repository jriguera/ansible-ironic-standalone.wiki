
This guide is focused on Ironic as standalone service to deploy baremetal 
servers. It describes how it works and if you think that something is 
incomplete or incorrect, please feel free to create a PR (Pull Request) with 
your updates.

Also, you can have a look at the Ironic user guide at 
http://docs.openstack.org/developer/ironic/deploy/user-guide.html


Ironic Components
-----------------

Ironic is an OpenStack project with those components:

##### Ironic-API
  The Ironic RESTful API service is used to enroll hardware that Ironic will 
  manage. A cloud administrator using an Ironic client usually registers the 
  hardware, specifying their attributes such as MAC addresses and IPMI 
  credentials. There can be multiple instances of the API service. The API 
  exposes a list of supported drivers and the names of conductor hosts 
  servicing them.

##### Ironic-Conductor
  Ironic Conductor service does the bulk of the work. You can see it as a worker
  for the **Ironic-API**. It is advisable to place the conductor service on an 
  isolated host, since it is the only service that requires access to both the 
  data plane and IPMI control plane. There can be multiple instances of the 
  conductor service to support various class of drivers and also to manage fail 
  over. Instances of the conductor service should be on separate nodes. Each 
  conductor can itself run many drivers to operate heterogeneous hardware. The
  commond drivers to use are **pxe_ipmitool** and the new and promissing 
  **agent_ipmitool**.

##### RabbitMQ
  All the OpenStack components need a messaging queue. AMQP is the messaging 
  technology chosen and the AMQP broker (RabbitMQ) allows all the componentes 
  communicate to one-another using Remote Procedure Calls (RPC) using a 
  publish/subscribe paradigm. Each service (no each process) creates the queues
  and use them to send and receive messages with routing keys for each 
  server/process. The API acts as a consumer when RPC calls are 
  request/response, otherwise it acts as a publisher only.

##### MySQL
  Most of the OpenStack components need a database to store the persistent data.
  Ironic will store all the data related to each object (node, chassis, ...). 
  That data is going to be accessed from the Conductors and API to read/write 
  the final status. SQLite is being used as default backend in all components, 
  just for testing purposes, it is hight advisable to setup an database server 
  as MySQL.

![Ironic deployment architecture](https://github.com/jriguera/ansible-ironic-standalone/blob/master/doc/deployment_architecture.png)

Ironic can make use of other OpenStack components like *keystone* (Identity)
to control authority of the clients and allow/deny the use of the API,
*glance* (Image storage) or *swift* (Object storage) to store the images to
use and deploy by the Conductor, *neutron* (Network) to setup the network
(for example the ports on the switches) ... This implementation does
not make use of those components because, it assumes:

* All clients are allowed to enroll/deploy/decommission servers. The user
  just need to know the URL of the Ironic-Api and provide an empty (fake) token.
* The network is plain, there is no need of controlling switches and ports.
  The Ironic server and baremetal clients are connected directly to the PXE 
  network using one NIC. The same applies for the IPMI network, it is possible 
  to setup another NIC to access that network. 
* The images are saved on the Ironic server, on local disk, and are available to
  other servers by HTTP when using Ironic Python Agent driver (IPA) or by TFTP 
  when using PXE with the default driver (by Ironic-Conductor).

-------------------------------------------------------------------------------------
Deployment architecture image from: http://docs.openstack.org/developer/ironic/deploy/user-guide.html