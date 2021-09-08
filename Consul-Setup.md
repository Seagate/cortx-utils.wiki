Follow the instructions on all the 3 nodes.
## Prerequisites
1. **Install cortx-prereq rpm**

   This rpm includes **Consul rpm** as well as all the dependencies for cortx-py-utils
   ```sh
   wget http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/rpm/install-cortx-prereq.sh
   sh install-cortx-prereq.sh
   ```
2. **Install cortx-py-utils**
   ```
   pkg_url="http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.9.2009/last_successful_prod/cortx_iso/"
   yum install -y $pkg_url/$(curl -s $pkg_url | grep cortx-py-utils | cut -d'"' -f2)
   ```
   OR

   Follow instructions till the installation of cortx-py-utils from [utils-build-guide](https://github.com/Seagate/cortx-utils/blob/main/py-utils/README.md).
3. **Install Consul**
   ```sh
   wget https://github.com/Seagate/cortx/releases/download/third-party-deps-1.0.0-0/third-party-centos-7.9.2009-1.0.0-0.tar.gz
   tar -xvf third-party-centos-7.9.2009-1.0.0-0.tar.gz
   cd centos-7.9.2009-2.0.0-latest/commons/consul/consul_1.9.1/
   yum install ./consul-1.9.1-1.x86_64.rpm -y
   ```


## Provisioning
- For 3-node provisioning perform each step on every node

- You can refer the updated template and sample config file for each stage [here](https://github.com/Seagate/cortx-utils/tree/main/py-utils/src/utils/setup/consul/templates).

### Post_Install
Create configuration file for Post_Install stage as shown in `/opt/seagate/cortx/utils/conf/consul.post_install.tmpl` and replace the template values with real values.

<details><summary>Sample Configuration file for 1 Node or 3 node setup</summary>

```yaml
# /tmp/consul.post_install
# No keys required for post_install
```
</details>

```sh
/opt/seagate/cortx/utils/bin/consul_setup post_install --config yaml:///tmp/consul.post_install
```

### Prepare
Create configuration file for Prepare stage as presented at `/opt/seagate/cortx/utils/conf/consul.prepare.tmpl` and replace the template values with real.

<details><summary>Sample Configuration file for 1 Node or 3 node setup</summary>

```yaml
# /tmp/consul.prepare
# No keys required for prepare
```
</details>

```
/opt/seagate/cortx/utils/bin/consul_setup prepare --config yaml:///tmp/consul.prepare
```

### Config
Create configuration file for Config stage as shown in `/opt/seagate/cortx/utils/conf/consul.config.tmpl.1-node` or `/opt/seagate/cortx/utils/conf/consul.config.tmpl.3-node` and replace the template values with real ones.

<details><summary>Sample Configuration file for 1-node setup</summary>

```yaml
## /tmp/consul.config.1-node
cortx:
 software:
   consul:
     config_path: /opt/consul/conf
     data_path: /opt/consul/data
server_node:
  8efd697708a8f7e428d3fd520c180795:
    network:
      data:
        private_fqdn: srvnode-1.data.private
        private_interfaces:
        - eth0
    roles:
      - consul_server 
```
</details>

<details><summary>Sample Configuration file for 3-node setup</summary>

```yaml
## /tmp/consul.config.3-node
cortx:
 software:
   consul:
     config_path: /opt/consul/conf
     data_path: /opt/consul/data
server_node:
  8efd697708a8f7e428d3fd520c180795:
    network:
      data:
        private_fqdn: srvnode-1.data.private
        private_interfaces:
        - eth0
    roles:
      - consul_server 
  8efd697708a8f7e428d3fd520c180795:
    network:
      data:
        private_fqdn: srvnode-2.data.private
        private_interfaces:
        - eth0
    roles:
      - consul_server 
  8efd697708a8f7e428d3fd520c180795:
    network:
      data:
        private_fqdn: srvnode-3.data.private
        private_interfaces:
        - eth0
    roles:
      - consul_server 
```
</details>

```
/opt/seagate/cortx/utils/bin/consul_setup config --config yaml:///tmp/consul.config.3-node
```

### Init
Create configuration file for Init stage as presented at `/opt/seagate/cortx/utils/conf/consul.init.tmpl` and replace the template values with real.

<details><summary>Sample Configuration file for 1 Node or 3 node setup</summary>

```yaml
# /tmp/consul.init
# No keys required for init
```
</details>

```sh
/opt/seagate/cortx/utils/bin/consul_setup init --config yaml:///tmp/consul.init
```
_Now, The consul should be up and running on all 3 nodes_


### Test (Optional)
Install the cortx-py-utils-test rpm as described [here](https://github.com/Seagate/cortx-utils/blob/main/py-utils/test/README.md).

Create configuration file for Test as presented at `/opt/seagate/cortx/utils/conf/consul.test.tmpl` and replace the template values with real.

<details><summary>Sample Configuration file for 1 Node or 3 node setup</summary>

```yaml
# /tmp/consul.test
# No keys required for test
```
</details>

```sh
/opt/seagate/cortx/utils/bin/consul_setup test --config yaml:///tmp/consul.test
```

### Reset
Create configuration file for Reset stage as presented at `/opt/seagate/cortx/utils/conf/consul.reset.tmpl` and replace the template values with real.

<details><summary>Sample Configuration file for 1 Node or 3 node setup</summary>

```yaml
# /tmp/consul.reset
# No keys required for reset
```
</details>

```sh
/opt/seagate/cortx/utils/bin/consul_setup reset --config yaml:///tmp/consul.reset
```

### Cleanup
Create configuration file for Cleanup stage as per template present at `/opt/seagate/cortx/utils/conf/consul.cleanup.tmpl.1-node` or `/opt/seagate/cortx/utils/conf/consul.cleanup.tmpl.3-node` and replace the template values with real.

<details><summary>Sample Configuration file for 1 Node or 3 node setup</summary>

```yaml
# /tmp/consul.cleanup
cortx:
  software:
    consul:
      config_path: /opt/consul/conf
      data_path: /opt/consul/data
```
</details>

1. **Normal**: 
    configurations done till and excluding post_install stage will be undone/removed.
   ```sh
   /opt/seagate/cortx/utils/bin/consul_setup cleanup --config yaml:///tmp/consul.cleanup
   ```
2. **Pre-Factory**:
    configurations done till and including post_install stage will be undone/removed.
   ```sh
   /opt/seagate/cortx/utils/bin/consul_setup cleanup --config yaml:///tmp/consul.cleanup --pre-factory
   ```
