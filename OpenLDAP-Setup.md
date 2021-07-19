# Install cortx-utils rpm 
Follow installation steps till installation of cortx-py-utils from [utils-build-guide](https://github.com/Seagate/cortx-utils/blob/main/py-utils/README.md)

# Install below rpm's :
`yum install -y openldap-servers openldap-clients openldap-devel`
# Install below python ldap package (pip dependency) :
`pip3 install python-ldap`
# Start slapd services :
`systemctl start slapd`

Note : logs are dumped at - `/var/log/seagate/utils/openldap/OpenldapProvisioning.log`

# Below phases are involved in OpenLDAP Provisioning :


## Post Install

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup post_install --config "yaml:///opt/seagate/cortx/utils/conf/openldap.post_install.tmpl.1-node"`

## Prepare

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup prepare --config "yaml:///opt/seagate/cortx/utils/conf/openldap.prepare.tmpl.1-node"`

## Config

Below is Sample template file format -

```json
server_node:
  0449364d92b2ba3915fcd8416014cff7:
    cluster_id: "3f670dd0-17cf-4ef3-9d8b-e1fb6a14c0f6"
    hostname: "ssc-vm-3780.colo.seagate.com"
    network:
      data:
        public_fqdn: "srvnode-1.data.public"
        private_fqdn: "srvnode-1.data.private"
    
cortx:
  software:
    openldap:
      base_dn: "dc=seagate,dc=com"
      bind_base_dn: "cn=admin,dc=seagate,dc=com"
      root:
        user: "admin"
        secret: "gAAAAABgiBKtyL7Y0QUvbsNeaJRvh7ihTq9EQDCiZlGkO2k2doSEepB0-dYFPM3V12NyjagS3oCU5YcO6JPBTe5pEMaTKbVPDg=="
      sgiam:
        user: "sgiamadmin"
        secret: "gAAAAABgiBLAMBszjHPiWewav73IoXq9Yjk0KKknknOhBaExo8Wc-13oaHQWH4AvuU1kTwomAZibVVxNE_aVZHV4_TIuBL94zg=="
cluster:
  3f670dd0-17cf-4ef3-9d8b-e1fb6a14c0f6:
    site:
      storage_set_count: "1"
    storage_set:
    - server_nodes: "['0449364d92b2ba3915fcd8416014cff7']"
                      
```

Append public and private fqdn entries to existing entries in `/etc/hosts`

e.g - srvnode-1.data.public,srvnode-1.data.private

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup config --config "yaml:///opt/seagate/cortx/utils/conf/openldap.config.tmpl.1-node"`

## Init

Get the hostname by running :

`$hostname`

Get the machine-id from here :

`$cat /etc/machine-id`

Get the cluster-id from this file :

`/opt/seagate/cortx/s3/s3backgrounddelete/s3_cluster.yaml`

Edit the `/opt/seagate/cortx/utils/conf/openldap.init.tmpl.1-node` file with below substitutions :

`TMPL_MACHINE_ID		- Machine ID from above`

`TMPL_CLUSTER_ID		- Cluster ID from above`

`TMPL_HOSTNAME			- Host name from above`

`TMPL_PUBLIC_FQDN		- srvnode-1.data.public`

`TMPL_PRIVATE_FQDN		- srvnode-1.data.private`

`TMPL_BASE_DN			- dc=seagate,dc=com`

`TMPL_BIND_BASE_DN		- cn=admin,dc=seagate,dc=com`

`TMPL_ROOT_USER			- admin`

`TMPL_ROOT_SECRET_KEY	 	- gAAAAABgiBKtyL7Y0QUvbsNeaJRvh7ihTq9EQDCiZlGkO2k2doSEepB0-dYFPM3V12NyjagS3oCU5YcO6JPBTe5pEMaTKbVPDg==`

`TMPL_SGIAM_USER		- sgiamadmin`

`TMPL_SGIAM_SECRET_KEY		- gAAAAABgiBLAMBszjHPiWewav73IoXq9Yjk0KKknknOhBaExo8Wc-13oaHQWH4AvuU1kTwomAZibVVxNE_aVZHV4_TIuBL94zg==`

`TMPL_STORAGE_SET_COUNT		- 1`

Append public and private fqdn entries to existing entries in `/etc/hosts`

e.g append below line to the line containing localhost in `/etc/hosts` file :

`srvnode-1.data.public srvnode-1.data.private` 

Below is a sample template file format for init -

```json
server_node:
  0449364d92b2ba3915fcd8416014cff7:
    cluster_id: "3f670dd0-17cf-4ef3-9d8b-e1fb6a14c0f6"
    hostname: "ssc-vm-3780.colo.seagate.com"
    network:
      data:
        public_fqdn: "srvnode-1.data.public"
        private_fqdn: "srvnode-1.data.private"
    
cortx:
  software:
    openldap:
      base_dn: "dc=seagate,dc=com"
      bind_base_dn: "cn=admin,dc=seagate,dc=com"
      root:
        user: "admin"
        secret: "gAAAAABgiBKtyL7Y0QUvbsNeaJRvh7ihTq9EQDCiZlGkO2k2doSEepB0-dYFPM3V12NyjagS3oCU5YcO6JPBTe5pEMaTKbVPDg=="
      sgiam:
        user: "sgiamadmin"
        secret: "gAAAAABgiBLAMBszjHPiWewav73IoXq9Yjk0KKknknOhBaExo8Wc-13oaHQWH4AvuU1kTwomAZibVVxNE_aVZHV4_TIuBL94zg=="
cluster:
  3f670dd0-17cf-4ef3-9d8b-e1fb6a14c0f6:
    site:
      storage_set_count: "1"
    storage_set:
    - server_nodes: "['0449364d92b2ba3915fcd8416014cff7']"
```

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup init --config "yaml:///opt/seagate/cortx/utils/conf/openldap.init.tmpl.1-node"`


# Apart from these, we can have other phases like below :

## Test

Below is Sample template file format -

```json
server_node:
  0449364d92b2ba3915fcd8416014cff7:
    cluster_id: "3f670dd0-17cf-4ef3-9d8b-e1fb6a14c0f6"
    hostname: "ssc-vm-3780.colo.seagate.com"
    network:
      data:
        public_fqdn: "srvnode-1.data.public"
        private_fqdn: "srvnode-1.data.private"
    s3_instances: "1"
cortx:
  software:
    openldap:
      base_dn: "dc=seagate,dc=com"
      bind_base_dn: "cn=admin,dc=seagate,dc=com"
      syncrepl_base_dn: "olcDatabase={2}mdb,cn=config"
      syncrepl_bind_base_dn: "cn=admin,cn=config"
      serverID_base_dn: "cn=config"
      serverID_bind_base_dn: "cn=admin,cn=config"
cluster:
  3f670dd0-17cf-4ef3-9d8b-e1fb6a14c0f6:
    site:
      storage_set_count: "1"
    storage_set:
    - server_nodes: "['0449364d92b2ba3915fcd8416014cff7','72a6276c800541189e8737969121333a','e3c64cd836b146dca64855c4f6c0282c']"
```

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup test --config "yaml:///opt/seagate/cortx/utils/conf/openldap.test.tmpl.1-node"`

## Reset

## Cleanup