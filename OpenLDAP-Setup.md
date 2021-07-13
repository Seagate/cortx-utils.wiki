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


To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup config --config $URL`

$URL can be "yaml:///opt/seagate/cortx/utils/conf/utils.config.tmpl.1-node"

## Init

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup init --config $URL`

$URL can be "yaml:///opt/seagate/cortx/utils/conf/utils.init.tmpl.1-node"

# Apart from these, we can have other phases like below :

## Test

## Reset

## Cleanup