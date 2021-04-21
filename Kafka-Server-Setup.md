# Kafka 1 node Setup
Download the kafka rpm using the command and install it
```
$ curl "http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/centos/centos-7.8.2003-2.0.0-latest/commons/kafka/kafka-2.13_2.7.0-el7.x86_64.rpm" -o kafka.rpm
$ yum install kafka.rpm
```

#### Kafka Configuration
The following has to be configured in /opt/kafka/config/server.properties.\

Configure the below if hostname or FQDN is used in zookeeper.connect,
```
# The address the socket server listens on. It will get the value returned from
# java.net.InetAddress.getCanonicalHostName() if not configured.
#   FORMAT:
#     listeners = listener_name://host_name:port
#   EXAMPLE:
#     listeners = PLAINTEXT://your.host.name:9092
listeners=PLAINTEXT://{hostname/FQDN}:9092
```

Configure the below to make **delete(purge)** interface work, 
```
# The interval at which log segments are checked to see if they can be deleted according 
# to the retention policies 
log.retention.check.interval.ms=1 
log.delete.delay.ms=1 
log.flush.offset.checkpoint.interval.ms=1 
```

To start the zookeeper server,
```
$ systemctl start kafka-zookeeper.service
```
Start the kafka broker service,
```
$ systemctl start kafka.service
```

To stop the kafka broker service,
```
$ systemctl stop kafka.service
```
To stop the zookeeper server,
```
$ systemctl stop kafka-zookeeper.service
```

# Kafka 3 node Cluster Setup
Download kafka rpm using the command and install it in all the nodes
```
$ curl "http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/centos/centos-7.8.2003-2.0.0-latest/commons/kafka/kafka-2.13_2.7.0-el7.x86_64.rpm" -o kafka.rpm
$ yum install kafka.rpm
```

#### Kafka Configuration
The following has to be configured in /opt/kafka/config/server.properties across nodes.\
Configure the below to make **delete(purge)** interface work,\ 
```
# The interval at which log segments are checked to see if they can be deleted according 
# to the retention policies 
log.retention.check.interval.ms=1 
log.delete.delay.ms=1 
log.flush.offset.checkpoint.interval.ms=1 
```

For zookeeper setup, you can use the zookeeper which comes along with the kafka package or you can separately download the zookeeper package. For using the zookeeper which is in the kafka package follow the below steps and repeat on every node in the cluster.  

Define the configuration for the zookeeper in the /opt/kafka/config/zookeeper.properties file by the following configuration parameters -
```
tickTime=2000
initLimit=10
syncLimit=5
dataDir=<path for data directory>
dataLogDir=<path for log data directory (if not defined, then datadir will be used)>
clientPort=2181
server.1=<node 1 address>:2888:3888
server.2=<node 2 address>:2888:3888
server.3=<node 3 address>:2888:3888
autopurge.snapRetainCount=3
autopurge.purgeInterval=24
```

The details for the configuration parameters can be found at https://zookeeper.apache.org/doc/current/zookeeperStarted.html.  

In the dataDir folder, add a file myid and add the node id 1 to the file in the first node. (This must be a single integer value).\
Similarly, for nodes 2 and 3, add their respective ids in dataDir/myid file on the respective nodes.  

Start the zookeeper server from all the nodes using the config defined above
```
$ systemctl start kafka-zookeeper.service
```

Update the kafka server configuration in the /opt/kafka/config/server.properties file as follows  

Define a unique broker id for each kafka server.
```
broker.id=0 
```
Note : It is possible to have multiple kafka server instances on a single node. In that case we need to define separate server.properties file for each instance.  

Define a directory for storing of log files

log.dirs=<path for storing logs>
Note : It is possible to define a comma separated list of directories  

To form a cluster of 3 nodes, add a comma separated list of node and port addresses in the zookeeper.connect parameter so that if a zookeeper instance fails, the node will automatically try to connect to the next available address
```
zookeeper.connect= <node 1 address>:2181,<node 2 address>:2181,<node 3 address>:2181
```

Configure the below if hostname or FQDN is used in zookeeper.connect,
```
# The address the socket server listens on. It will get the value returned from
# java.net.InetAddress.getCanonicalHostName() if not configured.
#   FORMAT:
#     listeners = listener_name://host_name:port
#   EXAMPLE:
#     listeners = PLAINTEXT://your.host.name:9092
listeners=PLAINTEXT://{hostname/FQDN}:9092
```

Repeat the above steps for each node in the cluster.  


Run the kafka server on each node,
```
$ systemctl start kafka.service
```

To stop the kafka broker service on each node,
```
$ systemctl stop kafka.service
```
To stop the zookeeper server on each node,
```
$ systemctl stop kafka-zookeeper.service
```