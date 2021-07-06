# (TBD) Install cortx-utils rpm by creating custom build or cloning the cortx-utils repo

# Install below rpm's :
"openldap-servers", "openldap-clients"

# Install pip3 package :
"cryptography"

# Start slapd services :
`systemctl start slapd`

# Below phases are involved in OpenLDAP Provisioning :

## Post Install

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup post_install --config $URL`

$URL can be /opt/seagate/cortx/utils/conf/utils.post_install.tmpl.1-node

## Prepare

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup prepare --config $URL`

## Config

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup config --config $URL`

## Init

To run, execute `/opt/seagate/cortx/utils/bin/openldap_setup init --config $URL`

# Apart from these, we can have other phases like below :

## Test

## Reset

## Cleanup