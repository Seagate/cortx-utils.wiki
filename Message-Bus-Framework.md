# Overview
## MessageBus
Message bus framework offers an infrastructure which can be interoperable with other MQ clients. Without getting more details into the configured MQ client, users are able to interact with the MQ in a generic way provided by the Message bus framework. Message bus objects can be constructed by passing user required configuration to it. Message bus returns a handle that is to be used to create a producer or consumer.

## Prerequisites
Since this Messaging solution is going to work on the top of the following MQ. One of these must be installed on the cluster on which the MessageBus is going to be used.

* Kafka-python installed (or)
* Confluent-kafka-python installed

# Quick start guide
* Clients need to create just three objects to be able to send and receive messages to the bus. The objects must be of type MessageBus, Producer and Message to be able to produce a message.
* The objects must be of type MessageBus and Consumer to be able to consume a message.
* Topics are implicit in the library with the message type being configured/extracted in the MessageBus.
```
###importing MessageBus, Message, Producer, Consumer

from cortx.utils.message_bus.bus import MessageBus
from cortx.utils.message_bus.message import Message
from cortx.utils.message_bus import Producer, Consumer

###Defining required config
config = {
'bus': "kafka-python",
'topics': [{'name': "Alert", 'replication_factor': 3, 'policy': "Remove_on_ACK"}],
'client': [{'bootstrap_servers': 'localhost:9092'}],
'producer': [{'bootstrap_servers': 'localhost:9092'}],
'consumer': [{'bootstrap_servers': 'localhost:9092', 'auto_offset_reset': 'earliest', 'consumer_timeout_ms': 1000}]
}

###Initialize MessageBus
bus_instance = MessageBus({**config})

###Configuring Producer
prod_obj = Producer(bus_instance)


###Initializing a Message
msg_obj = Message("This is message", "Alert", "json")

###Send Messages
prod_obj.send(msg_obj)

###Configuring Consumer
cons_obj = Consumer(bus_instance)

###Subscribe and Receive messages
subscription = cons_obj.subscribe(['testing'], check)
msg_list = cons_obj.receive(subscription)

### At end do Unsubscribe
cons_obj.unsubscribe(subscription)

```

# Using MessageBus
## Importing Message Bus
MessageBus is the ultimate **singleton(Will explain later here below)** class which is going to implement the solution provided by this framework. It can be imported from cortx.utils.message_bus.bus package as given below.

```
from message_bus.bus import MessageBus

bus_instance1 = MessageBus({**config})
```
## Configuring MessageBus
Using MessageBus class users are able to configure the MQ client of their own choice. Currently the framework supports two MQ clients that are Kafka-python and Confluent-Kafka-Python. Below given code will initialize a MessageBus with Kafka-python broker. So that the user can able to directly using produce and consume to send and receive message through kafka-python.

### Defining Configuration of choice

config = {
'bus': "name of chosen mQ client as string",

'topics': [{list of topic need to be created and utilized as key-value pair}] ,

'client': [{Configuration of client for chosen mQ client as key-value pair eg. kafka-python client}],

'producer': [{Configuration of producer for chosen mQ client as key-value pair eg. kafka-python producer}],

'consumer': [{Configuration of consumer for chosen mQ client as key-value pair eg. kafka-python consumer]]

}

### Example:
```
config = {
    'bus': "kafka",
    'topics': [{'name': "Alert", 'replication_factor': 3, 'policy': "Remove_on_ACK"}],
    'client': [{'bootstrap_servers': 'localhost:9092'}],
    'producer': [{'bootstrap_servers': 'localhost:9092'}],
    'consumer': [{'bootstrap_servers': 'localhost:9092', 'auto_offset_reset': 'earliest', 'consumer_timeout_ms': 1000}]
    }
```

## Singleton
MessageBus class was implemented with a singleton pattern means users are able to create multiple objects with the MessageBus class in the same place but the MessageBus singleton pattern will return the same object if the object is created already.
```
bus_instance1 = MessageBus({**config})
bus_instance2 = MessageBus({**config})
#Will return same object    
assert id(bus_instance1) == id(bus_instance2)
```
