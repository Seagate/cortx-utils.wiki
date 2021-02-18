## Pre-Requisites:
* Kafka has been installed at path /opt/kafka. Kafka configuration is complete and it is running.
For more details refer [Kafka setup](https://github.com/Seagate/cortx-utils/wiki/Kafka-Server-Setup)
* Required rpm packages are installed: gcc, python3-devel
* /etc/cortx directory exists

## Confstore keys accessed by cortx-py-utils provisioning
`cluster>server_nodes`

`cluster>{server_node}>roles`

`cluster>{server_node}>network>mgmt>public_ip`

## Install cortx-py-utils rpm
Get the rpm.

`#yum install -y cortx-py-utils-1.0.0-90_8b3c613.noarch.rpm `  <== RPM name would be different

## Flow of operations
* In the "post_install" phase, required python packages are installed.
* In config phase of setup activity, it fetches mgmt public IP addresses for such server nodes. It creates /etc/cortx/message_bus.conf file based on this data.
* In test phase, it validates that message bus is working fine by below actions:
> *  create a message_type
> *  Send a test message using producer class
> *  Get that message using consumer class.
> *  If the received message matches with the sent one, return success.

## Provisioning steps:

### Post Install 
`/opt/seagate/cortx/utils/bin/utils_setup post_install --config json:///tmp/cortx-config-new`

### Config 
`/opt/seagate/cortx/utils/bin/utils_setup config --config json:///tmp/cortx-config-new`

### Test
`/opt/seagate/cortx/utils/bin/utils_setup test --config json:///tmp/cortx-config-new`

### Sample JSON file representing ConfStore Keys
`
cat /tmp/cortx-config-new
{
	"cluster": {
		"cluster_id": "e766bd52-c19c-45b6-9c91-663fd8203c2e",
		"server_nodes": {
			"7c4fd75dfedd7662e6a39b0a53274922": "srvnode-1"
		},
		"srvnode-1": {
			"node_type": "VM",
			"roles": [
				"primary",
				"openldap_server",
				"kafka_server"
			],
			"network": {
				"mgmt": {
					"interfaces": [
						"eth0"
					],
					"public_ip": "10.230.245.52",
					"netmask": null,
					"gateway": null
				}
			}
		}
	}
}
`