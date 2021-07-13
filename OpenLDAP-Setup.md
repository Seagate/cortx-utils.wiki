# Install cortx-utils rpm 
Follow installation steps from [utils-build-guide](https://github.com/Seagate/cortx-utils/blob/main/py-utils/README.md)

# Install below rpm's :
` yum install -y openldap-servers openldap-clients`
# Start slapd services :
`systemctl start slapd`

# Below phases are involved in OpenLDAP Provisioning :

Note : logs are dumped at - `/var/log/seagate/s3/OpenldapConfigLog.log`

## Post Install

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup post_install --config $URL`

$URL can be "yaml:///opt/seagate/cortx/utils/conf/utils.post_install.tmpl.1-node"

## Prepare

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup prepare --config $URL`

$URL can be "yaml:///opt/seagate/cortx/utils/conf/utils.prepare.tmpl.1-node"

## Config
Install below python-ldap dependency -

yum install openldap-devel

pip3 install python-ldap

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


To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup config --config $URL`

$URL can be "yaml:///opt/seagate/cortx/utils/conf/utils.config.tmpl.1-node"

## Init

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup init --config $URL`

$URL can be "yaml:///opt/seagate/cortx/utils/conf/utils.init.tmpl.1-node"

# Apart from these, we can have other phases like below :

## Test

## Reset

## Cleanup