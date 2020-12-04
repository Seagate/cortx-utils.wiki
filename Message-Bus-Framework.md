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
