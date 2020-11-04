## Overview
Validation Framework offers an infrastructure and collection of checks for various things in the system. While performing activities on the system, these simple checks can be invoked to ensure that preconditions are met before any operation is performed on the system. The checks include the following 

* Hardware Requirements
* Network Connectivity 
* Service Status
* Storage Connectivity
* System Health
* etc. 

## Using Validation Framework
There are two ways the validations can be invoked.
* Python APIs (For Python SW Components)
* Command line (For Shell script or programs in other languages)

If validation fails, cortx.utils.validator.error.VError exception is generated. VError has following properties
* rc: Error Code
* desc: Description of the Error

If validation completes successfully no output is generated. 

`Note: When invoking from command line return code can be checked for errors in validation along with output posted on Standard Error.`

## Validation Framework Python API
All kinds of validations in the framework provides following interface pattern
```
validate(v_type, args=[])
```

Below are the list of validation classes and interfaces.

###  utils.validator.v_network.NetworkV
```
NetworkV().validate('connectivity', [ip1, ip2, ...])
NetworkV().validate('passwordless', [root, node1, node2, ...])
```
Example:
```python
cortx.utils.validator.v_network import NetworkV

ip1 = 192.168.1.1
ip2 = 192.168.1.2

try:
    # Perform Network Validation 
    NetworkV().validate('connectivity', [ip1, ip2])
    NetworkV().validate('passwordless', [root, 'srvnode-1', 'srvnode-2', ...])
except VError as e:
   sys.stderr.write("error(%s): validation failed. %s" %(e.rc, e.desc))
   # Abort operation 
```

###  utils.validator.v_hardware.HardwareV
```
HardwareV().validate('rpm', rpm_name, [node1,node2])
HardwareV().validate('hca', [node1,node2])
HardwareV().validate('hca_ports', [node1,node2])
HardwareV().validate('lsb_hba', [node1,node2])
HardwareV().validate('lsb_hba_ports', [node1,node2])
```
Example:
```python
cortx.utils.validator.v_hardware import HardwareV

try:
    # Hardware Pre-Checks
    HardwareV().validate('rpm', rpm_name, [node1,node2])
    HardwareV().validate('hca', [node1,node2])
    HardwareV().validate('hca_ports', [node1,node2])
    HardwareV().validate('lsb_hba', [node1,node2])
    HardwareV().validate('lsb_hba_ports', [node1,node2])

except VError as e:
   sys.stderr.write("error(%s): validation failed. %s" %(e.rc, e.desc))
   # Abort operation 
```

###  utils.validator.v_consul.ConsulV
```
ConsulV().validate('service', [host, port])
```
Example:
```python
cortx.utils.validator.v_consul import ConsulV

try:
    # Check Consul Service is UP
    ConsulV().validate('service', ['localhost', '8500'])

except VError as e:
   sys.stderr.write("error(%s): validation failed. %s" %(e.rc, e.desc))
   # Abort operation 
```

###  utils.validator.v_storage.StorageV
```
StorageV().validate('luns', [node1,node2])
StorageV().validate('lvms', [node1,node2])
StorageV().validate('luns_accessible', [node1,node2])
StorageV().validate('volumes_mapped', [node1,node2])
StorageV().validate('lvm_size', [node1,node2])
```
Example:
```python
cortx.utils.validator.v_storage import StorageV

try:
    # Check luns and lvms details on given nodes
    StorageV().validate('luns', [node1,node2])
    StorageV().validate('lvms', [node1,node2])
    StorageV().validate('luns_accessible', [node1,node2])
    StorageV().validate('volumes_mapped', [node1,node2])
    StorageV().validate('lvm_size', [node1,node2])

except VError as e:
   sys.stderr.write("error(%s): validation failed. %s" %(e.rc, e.desc))
   # Abort operation 
```

###  utils.validator.v_cluster.ClusterV
```
ClusterV().validate('pacemaker', [node1,node2])
ClusterV().validate('nodes', [node1,node2])
ClusterV().validate('failcount', [node1,node2])
ClusterV().validate('status', [node1,node2])
ClusterV().validate('stonith_issues', [node1,node2])
```
Example:
```python
cortx.utils.validator.v_cluster import ClusterV

try:
    # All pcs checks on given nodes
    ClusterV().validate('pacemaker', [node1,node2])
    ClusterV().validate('nodes', [node1,node2])
    ClusterV().validate('failcount', [node1,node2])
    ClusterV().validate('status', [node1,node2])
    ClusterV().validate('stonith_issues', [node1,node2])

except VError as e:
   sys.stderr.write("error(%s): validation failed. %s" %(e.rc, e.desc))
   # Abort operation 
```

###  utils.validator.v_salt.SaltV
```
SaltV().validate('connectivity', [node1, node2])
```
Example:
```python
cortx.utils.validator.v_salt import SaltV

try:
    # Check salt minion connectivity
    SaltV().validate('minions', [node1, node2])

except VError as e:
   sys.stderr.write("error(%s): validation failed. %s" %(e.rc, e.desc))
   # Abort operation 
```

###  utils.validator.v_bmc.BmcV
```
BmcV().validate('accessible', [node1, node2])
BmcV().validate('stonith', [node, bmc_ip, bmc_user, bmc_pw])
```
Example:
```python
cortx.utils.validator.v_bmc import BmcV

try:
    # Check if BMC is accessible
    BmcV().validate('accessible', [node1, node2])
    # Check stonith configuration is correct or not
    BmcV().validate('stonith', [node, bmc_ip, bmc_user, bmc_pw])

except VError as e:
    sys.stderr.write("error(%s): validation failed. %s" %(e.rc, e.desc))
    # Abort operation 
```
## Validation Framework CLI
Below are the list of validation commands. Callers must check the return code of the command to know the result. Non Zero return code indicates, validation failed. Output of the command can be referred for the reasons of the failure. 

```Usage: 
$ validate <domain> <validation type> [<arg> <arg> ....]

Example: 
$ validate hardware rpm <rpm_name> <node-1> <node-2>
$ validate hardware hca <node-1> <node-2>
$ validate hardware hca_ports <node-1> <node-2>
$ validate hardware lsb_hba <node-1> <node-2>
$ validate hardware lsb_hba_ports <node-1> <node-2>
$ validate network connectivity <ip1> <ip2> <ip3> <ip4>
$ validate network passwordless root <node-1> <node-2>
$ validate storage luns <node-1> <node-2>
$ validate storage lvms <node-1> <node-2>
$ validate storage luns_accessible <node-1> <node-2>
$ validate storage volumes_mapped <node-1> <node-2>
$ validate storage lvm_size <node-1> <node-2>
$ validate cluster pacemaker <node-1> <node-2>
$ validate cluster nodes <node-1> <node-2>
$ validate cluster failcount <node-1> <node-2>
$ validate cluster status <node-1> <node-2>
$ validate cluster stonith_issues <node-1> <node-2>
$ validate consul service <host> <port>
$ validate salt minions <node-1> <node-2>
$ validate bmc accessible <node-1> <node-2>
$ validate bmc stonith <node> <bmc_ip> <bmc_user> <bmc_pw>
```