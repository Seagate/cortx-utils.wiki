## Pre-Requisites:
* Kafka has been installed at path /opt/kafka. Kafka configuration is complete and it is running.
For more details refer [Kafka setup](https://github.com/Seagate/cortx-utils/wiki/Kafka-Server-Setup).
Note that kafka may not be installed on all the nodes in CORTX cluster.
* /etc/cortx directory exists

### Confstore keys accessed by cortx-py-utils provisioning
`cortx>software>common>message_bus_type` ==> This indicates message bus type. Currently only "kafka" is supported.

`cortx>software>kafka>servers` ==> This key holds an array of values. Each value is of type "server-FQDN":"port". Port is optional.

### Required python packages
Refer [Required python packages](https://github.com/Seagate/cortx-utils/blob/main/py-utils/requirements.txt) to get the list of required python packages.

### Install cortx-py-utils rpm (on all nodes in the CORTX cluster)
Get the rpm.

`#yum install -y cortx-py-utils-2.0.0-90_8b3c613.noarch.rpm `  <== RPM name would be different

## Mini Provisioning - Interfaces and sequence
Supported interfaces for mini-provisioning are post_install, prepare, config, init, test, reset and cleanup. Meaningful interfaces are post_install, config and test. "reset" and "cleanup" interface support is in progress.
The sequence is post_install, config and then test.  
* In the "post_install" phase, it checks whether all required python packages are installed or not. If any such package is missing post_install phase will fail.
* In config phase of setup activity, it creates /etc/cortx/message_bus.conf file by using server and port information provided via confstore key.
* In test phase, it validates that message bus is working fine by below actions:
> *  create a message_type
> *  Send a test message using producer class
> *  Get that message using consumer class.
> *  If the received message matches with the sent one, return success.

### Provisioning steps:

#### Post Install (on all nodes)
`/opt/seagate/cortx/utils/bin/utils_setup post_install --config json:///tmp/cortx-config-new`

#### Config (on all nodes)
`/opt/seagate/cortx/utils/bin/utils_setup config --config json:///tmp/cortx-config-new`

#### Test (on node where kafka is installed)
`/opt/seagate/cortx/utils/bin/utils_setup test --config json:///tmp/cortx-config-new`
Note: work on running the "test" phase from any node is in progress.

#### Sample JSON file representing ConfStore Keys
{
  "cortx": {
    "software": {
      "common": {
        "message_bus_type": "kafka"
      },
      "kafka": {
        "servers": [
          "ssc-vm-1595.colo.seagate.com:9092",
          "ssc-vm-1594.colo.seagate.com",
          "ssc-vm-1603.colo.seagate.com:9092",
        ]
      }
    }
  }
}

## Templates for every mini provisioning step
After installation of cortx-py-utils, the templates will be available at "/opt/seagate/cortx/utils/conf".
One can refer to these template in repo at [location](https://github.com/Seagate/cortx-utils/tree/main/py-utils/src/setup/templates)