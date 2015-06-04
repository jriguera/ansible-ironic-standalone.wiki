
Cloud-Config, Config-Drive, Cloud-Init, ... wait .. what are those things?

##### Cloud-Init 
   It is a tool used to perform initial setup on cloud nodes, including 
   networking, SSH keys, timezone, user data injection, and more. It is a 
   service that runs on the guest, and supports various Linux distributions 
   including Fedora, RHEL, and Ubuntu, even Windows on the latest versions.

##### Cloud-Config
   It is format implementing a declarative syntax for many common configuration 
   items for Cloud-Init, making it easy to accomplish many tasks. It also allows 
   you to specify arbitrary commands for anything that falls outside of the 
   predefined declarative capabilities. Let's say, it is a YAML configuration
   file for Cloud-Init.

##### Config-Drive
   It is a kind of configuration provider for Cloud-Init used by OpenStack. 
   Cloud-Init has different providers known as **Datasources**, which are sources 
   of configuration data for Cloud-init that typically come from the user 
   (*user_data*) or come from the stack that created the configuration drive 
   (*metadata*). Typical userdata would include files, yaml, and shell scripts 
   while typical metadata would include server name, instance id, display name
   and other cloud specific details.


Ok, coming back to our use cases, Ironic-client can read a Cloud-Config structure 
which  is going to make available on the baremetal host using a Cloud-Drive
partition.  Of course, the image needs Cloud-Init support, that means, it has 
to run Cloud-Init as part of the booting process ... (well, let's see).


Cloud-Init
----------

First of all, see how to create manually a Cloud-Init configuration for 
OpenStack based on http://docs.openstack.org/user-guide/cli_config_drive.html .
Ironic-client does not need to read a ISO file, a folder with all the files is
enough, those are the minimun files for a standard Ubuntu/Debian image:

```shell
NAME="test1"
DOMAIN="example.com"
UUID="ironicnodeuuid"
RSA_PUBLIC_KEY="PUT-HERE-YOUR-SSH-PUBLIC-KEY ubuntu@server"
IP="10.0.0.10"
GW="10.0.0.1"
# Create a temp folder structure
mkdir -p /tmp/$NAME/openstack/latest \
         /tmp/$NAME/openstack/content \
         /tmp/$NAME/openstack/2012-08-10
# Create the main file
cat <<EOF > "/tmp/$NAME/openstack/latest/meta_data.json"
{
  "availability_zone": "",
  "files": [
    {
      "content_path": "/content/0000",
      "path": "/etc/network/interfaces"
    }
  ],
  "hostname": "${NAME}.${DOMAIN}",
  "name": "${NAME}",
  "meta": {},
  "public_keys": {
    "mykey": "ssh-rsa $RSA_PUBLIC_KEY"
  },
  "uuid": "$UUID"
}
EOF
# Copy the same file to both locations ...
cp /tmp/$NAME/openstack/latest/meta_data.json \
/tmp/$NAME/openstack/2012-08-10
# Create the interfaces network file to
cat <<EOF > "/tmp/$NAME/openstack/content/0000"
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
address ${IP}
netmask 255.255.255.0
gateway ${GW}
EOF
```

As you can see the Cloud-Init configuration is not difficult to understand, it 
is a ``meta_data.json`` with all the metadata and also with references to other 
files to inject, in this example the ``/etc/network/interfaces`` file. You 
can add more files in the same way.

But, wait ... we are talking about Cloud-Init, but strictly speaking, Ironic
does not need Cloud-Init. It is using the approach of a Config-Drive partition 
because Cloud-Init is becoming a de facto standard for Cloud-Operating 
systems and people are using the same images to deploy on EC2, OpenStack and
VMs. In fact, to avoid that dependency with Cloud-Init people are working on
an [agnostic way to define the network configuration](https://review.openstack.org/#/c/167003)
based on [Glean](https://github.com/openstack-infra/glean).

To support also the new approach for network configuration you have to 
create a new file ``network_info.json`` on the same folders as the metadata
file, with this content (remember to define the variables!)::

```json
{
"links": [
    {
        "id": "${NIC}",
        "type": "phy",
        "ethernet_mac_address": "${MAC}",
        "mtu":1500
    }
],
"networks": [
    {
        "id": "publicnet-ipv",
        "type": "ipv4",
        "link": "${NIC}",
        "ip_address": "${IPADDRESS}",
        "netmask": "${IPNETMASK}",
        "dns_nameservers": [
            "${NAMESERVER}"
        ],
        "routes": [
            {
                "network": "0.0.0.0",
                "netmask": "0.0.0.0",
                "gateway": "${IPGATEWAY}"
            }
        ]
    }
],
"services": [
    {
        "type": "dns",
        "address": "${NAMESERVER}"
    }
]
}
```

Coming back to a Cloud-Init configuration, we can assume that we have an
image with Cloud-Init support (remember, de facto standard tool), so 
another interesting point is you can create a ``user_data`` file (next to 
``meta_data.json``, in both folders) and define a complete Cloud-Init 
configuration by using:

 * Shell script which will run at startup (starts with #!)
 * [Cloud config file](http://cloudinit.readthedocs.org/en/latest/topics/examples.html) (starts with #cloud-config)

That means, that you do not need to create such files with network settings,
neither use ``network_info.json`` because is not depending on which 
distributions are supported by Glean, since nowadays Cloud-Init has support
on distributions like [Coreos](https://coreos.com/docs/cluster-management/setup/cloudinit-cloud-config), [Windows](http://www.cloudbase.it/cloud-init-for-windows-instances) ...

More information about Cloud-Init here: http://cloudinit.readthedocs.org/en/latest/