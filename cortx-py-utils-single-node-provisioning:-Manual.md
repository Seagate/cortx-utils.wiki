## Pre-Requisites:
Kafka has been installed at path /opt/kafka. For more details refer 

## Confstore keys accessed by cortx-py-utils provisioning
cluster>server_nodes
cluster>{server_node}>roles
cluster>{server_node}>network>mgmt>public_ip

## Install cortx-py-utils rpm
Get the rpm from http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/last_successful/
#yum install -y cortx-py-utils-1.0.0-90_8b3c613.noarch.rpm   <== RPM name would be different

## Create a JSON configuration file 
(this file will be provided by provisioner)

## Flow of operations
In the provided confstore file, the setup script will look for server_nodes with role "kafka_server". 
It fetches mgmt public IP addresses for such server nodes.
In config phase of setup activity, it creates /etc/cortx/message_bus.conf file based on above data.
In test phase, it validates that message bus is working fine by below actions:
1. create a message_type
2. Send a test message using producer class
3. Get that message using consumer class.
4. If the received message matches with the sent one, return success.

## Provisioning steps:

### Post Install 
python3 /usr/lib/python3.6/site-packages/cortx/utils/setup/setup_cli.py post_install json:///tmp/cortx-config-new

### Config 
python3 /usr/lib/python3.6/site-packages/cortx/utils/setup/setup_cli.py config json:///tmp/cortx-config-new

### Test
python3 /usr/lib/python3.6/site-packages/cortx/utils/setup/setup_cli.py test json:///tmp/cortx-config-new