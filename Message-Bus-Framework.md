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
from cortx.utils.message_bus.bus import MessageBus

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

**Example:**
```
config = {
    'bus': "kafka",
    'topics': [{'name': "Alert", 'replication_factor': 3, 'policy': "Remove_on_ACK"}],
    'client': [{'bootstrap_servers': 'localhost:9092'}],
    'producer': [{'bootstrap_servers': 'localhost:9092'}],
    'consumer': [{'bootstrap_servers': 'localhost:9092', 'auto_offset_reset': 'earliest', 'consumer_timeout_ms': 1000}]
    }
```

### Singleton
MessageBus class was implemented with a singleton pattern means users are able to create multiple objects with the MessageBus class in the same place but the MessageBus singleton pattern will return the same object if the object is created already.
```
bus_instance1 = MessageBus({**config})
bus_instance2 = MessageBus({**config})
#Will return same object    
assert id(bus_instance1) == id(bus_instance2)
```
The above example will return the same object for both bus_instance.

# Creating Producer
## Configuring Producer
Producer is where the user is going to produce/send their message to the end consumer or consumer groups. In the MessageBus framework calling the producer with the above created MessageBus instance will initialize a configured MQ broker and connect with the environment configured.

prod_obj = Producer({Configured MessageBus object as argument})

**Example:**
```
from cortx.utils.message_bus import Producer
prod_obj = Producer(bus_instance)
````
Above code will initialize a producer object.

## Message
Before sending a Message using the Producer. One must define a message in MessageBus using message class. Message class can be imported from cortx.utils.message_bus.message package.
```
from cortx.utils.message_bus.message import Message
```

After importing a message class, can define a message with its message string topic/ message type and format of message. Below given example serves the same as described.

msg_obj = Message("Message need to send" : string , "MessageType / Topic in which message need to be send" : string, "MessageFormat in which message need to be delivered" : string)

**Example:**
```
msg_obj = Message("This is an emergency message from sector A", "Alert", "json")
```
## Sending Message
Once the message object is created and ready to send. We can send the message using the producer object configured before.
```
prod_obj.send(msg_obj)
```
# Consumer
## Configuring Consumer
Consumer is the class where users are going to receive their subscribed topic messages. In MessageBus initialing the consumer can be done as given below.

cons_obj = Consumer({Configured MessageBus object as argument})

**Example:**
```
from cortx.utils.message_bus import Consumer
cons_obj = Consumer(bus_start)
```
## Subscribe
For receiving messages from the Message server in MessageBus framework one has to subscribe to a topic first and then receive the message where they are required.
subscription = cons_obj.subscribe('List of topics need to be subscribed for receiving messages' : list, 'notifier function' : function object/functors)

```
# Consumer subscribing to Alert messageType/Topic
subscription = cons_obj.subscribe(['Alert'], check)
```
_Note: Will see the explanation later, for what is that optional **check (functors)** argument passed_

## Receive
For receiving messages from the Message server in MessageBus framework one has to call receive method with subscription object from above step.

msg_list = cons_obj.receive(subscription object created by above method : object)

```
#Consumer started receiving messages from the message server
msg_list = cons_obj.receive(subscription)
```
Above code will return a list of received messages. Users can iterate through it to do useful things as they need.

# Notifier (Functors which passed as argument to subscribe)
Notifier is an argument to subscribe function. This is how clients can configure a notifier. In some cases users intend to be notified when messages arrive this is achieved by the setup of a notification object. Some clients can use it as a filter function so that filtered messages can be received.
In case we subscribe to multiple messageTypes but if we only want to receive messages of  Alert messageTyp this can be achieved as shown below.

def functor_name(topic: string):
    ##your conditions here
    return "Boolean flag as True or False"

**Example:**
```
#Define a check function as notifier/filter
def check(topic):
    if 'Alert' in topic :
        return True
    else:
        return False
 
from message_bus import Consumer
bus_instance = MessageBus('confluent')
cons_obj = Consumer(bus_instance)
 
Subscribing with notifier function as argument
 
subscription = cons_obj.subscribe(['Info', 'Alert'], check)
```
# Topics
Topics is a configurable object in the MessageBus framework. It is configured based on the configuration file.

**Example:**
```
{
'topics': [{'name': "Alert", 'replication_factor': 3, 'policy': "Remove_on_ACK"}]
}
```
_Refer configuring MessageBus given above for detailed example_

# Simple Example with Confluent
```
from cortx.utils.message_bus.bus import MessageBus
from cortx.utils.message_bus import Producer
from cortx.utils.message_bus import Consumer
from cortx.utils.message_bus.config import Config
from cortx.utils.message_bus.message import Message
 
def check(topic):
    if 'Critical' in topic :
        return True
    else:
        return False
 
def main():
 
    bus_instance = MessageBus('confluent')
    prod_obj = Producer(bus_instance)
 
    #Creating Message
    msg_obj = Message("Device heat seems too high", "Critical","json")
    #Sending Message
    prod_obj.send(msg_obj)
 
    cons_obj = Consumer(bus_instance)
    #Subscribe
    subscription = cons_obj.subscribe(['Critical'], check)
    #Receive
    msg_list = cons_obj.receive(subscription)
 
    # msg_list is iterable collection of messages
    for each in msg_list:
        print(each)
    #Unsubscribe
    unsubscription = cons_obj.unsubscribe(subscription)
 
if __name__ == "__main__":
    main()
```