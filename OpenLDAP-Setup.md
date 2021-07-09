# Install cortx-utils rpm 
Follow installation steps from [utils-build-guide](https://github.com/Seagate/cortx-utils/blob/main/py-utils/README.md)

# Install below rpm's :
` yum install -y openldap-servers openldap-clients`
# Start slapd services :
`systemctl start slapd`

# Create below files with respective contents :
`/opt/seagate/cortx/utils/conf/openldapsetup_prereqs.json`

{
  "post_install": {
    "rpms": ["openldap-servers", "openldap-clients"]
  },
  "prepare": {
  },
  "config": {
  },
  "init": {
  },
  "test" : {
  },
  "reset": {
  },
  "cleanup": {
  }
}

`/opt/seagate/cortx/utils/conf/openldap_prov_config.yaml`

POST_INSTALL:
PREPARE:
CONFIG:
  CONFSTORE_ROOTDN_PASSWD_KEY: "cortx>software>openldap>root>secret"
  CONFSTORE_LDAPADMIN_USER_KEY: "cortx>software>openldap>sgiam>user"
  CONFSTORE_LDAPADMIN_PASSWD_KEY: "cortx>software>openldap>sgiam>secret"
  CONFSTORE_STORAGE_SET_COUNT_KEY: "cluster>cluster-id>site>storage_set_count"
  CONFSTORE_STORAGE_SET_SERVER_NODES_KEY: "cluster>cluster-id>storage_set[storage-set-count]>server_nodes"
  CONFSTORE_CLUSTER_ID_KEY: "server_node>machine-id>cluster_id"
INIT:
TEST:
RESET:
CLEANUP:
BACKUP:
RESTORE:
UPGRADE:

# Below phases are involved in OpenLDAP Provisioning :

Note : logs are dumped at - `/var/log/seagate/s3/OpenldapConfigLog.log`

## Post Install

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup post_install --config $URL`

$URL can be "yaml:///opt/seagate/cortx/utils/conf/utils.post_install.tmpl.1-node"

## Prepare

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup prepare --config $URL`

$URL can be "yaml:///opt/seagate/cortx/utils/conf/utils.prepare.tmpl.1-node"

## Config

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup config --config $URL`

$URL can be "yaml:///opt/seagate/cortx/utils/conf/utils.config.tmpl.1-node"

## Init

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup init --config $URL`

$URL can be "yaml:///opt/seagate/cortx/utils/conf/utils.init.tmpl.1-node"

# Apart from these, we can have other phases like below :

## Test

## Reset

## Cleanup