The implementation was made in Ansible as a set of roles that are located in 
this repository. Ansible is just the way to put some glue between all the
components. The code is following the convention described in the
[Readme](https://github.com/jriguera/ansible-ironic-standalone/blob/master/roles/README.md)
file. These are the roles which have been created:

 - ``roles/mysql`` to setup a MySQL server and create the databases.
 - ``roles/rabbitmq`` to setup a message queue using RabbitMQ.
 - ``roles/ironic`` to setup the OpenStack Ironic daemons (API and Conductor).
 - ``roles/dnsmasq`` to setup a DHCP/PXE server for Ironic-Conductor.
 - ``roles/nginx`` (*optional*) to setup a HTTP server to serve images (for IPA).
 - ``roles/monit`` (*optional*) to setup process control with Monit.

Also, because the roles have no dependencies with others (internally and 
externally) you can choose which roles to apply. For example, if you already 
have a MySQL/RabbitMQ infrastructure (maybe because you are already using OpenStack),
you can skip those roles and use your current environment. The same applies to 
Nginx (HTTP server). Monit is just in charge of controlling the processes, so you 
can also skip it.

It is important to explain that this implementation is not ready to use iPXE 
protocol, Nginx is used because of the driver *agent_ipmitool*, it needs an HTTP 
server to provide the images to the IPA (Ironic Python Agent). Of course, setup 
iPXE should not be difficult, feel free to create a PR and if you do not want 
to use the driver *agent_ipmitool* you can skip the Ngnix role and its parameters.

The playbook ``setup-ironic.yml`` defines the roles (and variables) to apply to
4 groups of serves (``group_vars/database``, ``group_vars/messaging``, 
``group_vars/http``, ``group_vars/provisioning``). Each group can define a 
different server to apply the role/s. Depending of your infrastructure you may
need to change the NIC where the Conductor, Dnsmasq for DHCP/PXE and Nginx for 
HTTP serve of the images will be listening.

The aim of this implementation is to provide a cobbler substitute using 
OpenStack components:

 * Deterministic. Using the same deploy image and with the optional Cloud-Init 
   configuration, the user always will get the same result by re-deploying a 
   server.
 * IPMI Control. The Ironic-Conductor drivers support IPMI/ILO/... protocols so
   it is possible to control the hardware states and even get metrics.
 * Agnostic deploys. Ironic is able to deploy all Linux distros, even Windows
   servers since Cloud-Init is also supported on them.
 * Future integration with OpenStack infrastructure. In the future you can 
   reuse the same Database and Messaging Queue than the Openstack infrastructure. 
   Eventually you can implement a full integration within OpenStack by also using
   Identity, Glance, Swift ...

