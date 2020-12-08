# Overview
Message Bus Framework provides an **easy-to-use platform** which can be used to **send or receive messages across any component on a node to any other component on the other nodes**, reliably and efficiently, using message queues protocols e.g. AMQP. It is a common framework and agnostic to the messaging software e.g. Kafka, Rabbit MQ, etc.   

Typical list of features provided by Message Bus Framework
* **Send or Receive Messages**
* **Python or REST Interfaces**
* **Obtain Analytics about Message Queues**

Message Bus Framework implements a python framework and can consumed directly by python programs. Components which are written in other programming languages, can use REST interface to send and receive messages.

# Pre-requisite
Following setup has to be done before using message bus framework.

Initially Message Bus will be based on Kafka hence following packages will be required to be installed.
* Kafka [Quick start kafka_2.13-2.6.0](https://kafka.apache.org/quickstart)
* Confluent-kafka-python [confluent-kafka 1.5.x](https://pypi.org/project/confluent-kafka/)
* cortx-utils <SK: Please include rpm package name>

# Instantiating Message Bus 
A Message Bus instance is required to communicate and work with messages as shown in the example below.  

## MessageBus(message_servers, server_type) 

Where:\
&emsp;**message_servers**[Optional] List of **"&lt;host&gt;:&lt;port&gt;"** where Message Servers is active\
    **server_type**[Optional] Message Server Type e.g. **"Kafka"** (default) or **"RabbitMQ"** 


# Quick Start Guide
## Instantiating Message Bus 
```
from cortx.utils.message_bus import MessageBus
form cortx.utils.message_bus import MessageBusConfig

config = {
  'message_broker': 'kafka'
  'message_type': [{'name': "Alert", 'replication_factor': 3, 'policy': "Remove_on_ACK"}],
  'message_server': 'localhost:9092',
  'message_timeout': 1000,
  'message_offset': 'earliest'
}
message_bus_config = MessageBusConfig(config)
message_bus = MessageBus(message_bus_config)
```

## Sending Message
```
from cortx.utils.message_bus import MessageProducer

producer = MessageProducer(message_bus)

# Initialize a Message
message = Message("This is message", "Alert", "json")

# Send Message
producer.send(message)
```

## Sending Multiple Messages
```
from cortx.utils.message_bus import MessageProducer

producer = MessageProducer(message_bus)

# Initialize two Messages
message_1 = Message("This is first message", "Alert")
message_2 = Message("This is second message", "Alert")

# Sending Messages at a time [message_1,message_2, .., message_n]
producer.bulk_send('Alert', [message_1,message_2])
```
## Receiving Messages
```
from cortx.utils.message_bus import MessageConsumer

consumer = MessageConsumer(message_bus, message_type=['Alert'])
messages = consumer.receive()

#processing received messages
for each_message in messages:
        print(message) # Printing received messages
        do_some_action(each_message) # doing some required operations based on received messages

```

## Subscribing for Messages
```
from cortx.utils.message_bus import MessageConsumer

consumer = MessageConsumer(message_bus)
subscription = consumer.subscribe(['Alert'])
messages = consumer.receive(subscription)

#processing received messages
for each_message in messages:
        print(message) # Printing received messages
        do_some_action(each_message) # doing some required operations based on received messages

consumer.unsubscribe(subscription)
```

* Clients need to create just three objects to be able to send and receive messages to the bus. The objects must be of type MessageBus, Producer and Message to be able to produce a message.
* The objects must be of type MessageBus and Consumer to be able to consume a message.
* Topics are implicit in the library with the message type being configured/extracted in the MessageBus.
```
###importing MessageBus, Message, Producer, Consumer

from cortx.utils.message_bus.bus import MessageBus
from cortx.utils.message_bus.message import Message
from cortx.utils.message_bus import Producer, Consumer
form cortx.utils.message_bus.config import Config

###Defining required config
config = {
'bus': "kafka-python",
'topics': [{'name': "Alert", 'replication_factor': 3, 'policy': "Remove_on_ACK"}],
'client': [{'bootstrap_servers': 'localhost:9092'}],
'producer': [{'bootstrap_servers': 'localhost:9092'}],
'consumer': [{'bootstrap_servers': 'localhost:9092', 'auto_offset_reset': 'earliest', 'consumer_timeout_ms': 1000}]
}

config_obj = Config(config)

###Initialize MessageBus
busHandle = MessageBus(config_obj)

###Configuring Producer
prod_obj = Producer(busHandle)


###Initializing a Message
msg_obj = Message("This is message", "Alert", "json")

###Send Messages
prod_obj.send(msg_obj)

###Configuring Consumer
cons_obj = Consumer(busHandle)

###Subscribe and Receive messages
subscription = cons_obj.subscribe(['testing'])
msg_list = cons_obj.receive(subscription)

### At end do Unsubscribe
cons_obj.unsubscribe(subscription)

```

# Using MessageBus
## Importing Message Bus
MessageBus is the ultimate **singleton(Will explain later here below)** class which is going to implement the solution provided by this framework. It can be imported from cortx.utils.message_bus.bus package as given below.

busHandle = MessageBus(config_obj)

**config_obj:** Config should be type of class configuration which you can import from cortx.utils.message_bus.config , It contains MQ configuration details. It should be a object type.

```
from cortx.utils.message_bus.bus import MessageBus
from cortx.utils.message_bus.config import Config

config_obj = Config(config)
busHandle = MessageBus(config_obj)
```
## Configuring MessageBus
Using MessageBus class users are able to configure the MQ client of their own choice. Currently the framework supports two MQ clients that are Kafka-python and Confluent-Kafka-Python. Below given code will initialize a MessageBus with Kafka-python broker. So that the user can able to directly using produce and consume to send and receive message through kafka-python.

### Defining Configuration of choice

config = {
'bus': "",

'topics': [{}{}{}] ,

'client': [{}],

'producer': [{}],

'consumer': [{}]
}

**bus:** It should be the name of chosen mQ client. It should only be a string type.

**topics:** This will be list of messageTypes/ topics which need to be defined at the time of MessageBus class configuration itself. It should be a key-value pair.

**client:** This will be the configuration of client for chosen mQ client as key-value pair eg. kafka-python client.

**producer:** This will be the configuration of producer for chosen mQ client as key-value pair eg. kafka-python producer.

**consumer:** This will be the configuration of consumer for chosen mQ client as key-value pair eg. kafka-python consumer.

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
busHandle1 = MessageBus(config_obj)
busHandle2 = MessageBus(config_obj)
#Will return same object    
assert id(busHandle1) == id(busHandle2)
```
The above example will return the same object for both busHandle's.

# Creating Producer
## Configuring Producer
Producer is where the user is going to produce/send their message to the end consumer or consumer groups. In the MessageBus framework calling the producer with the above created MessageBus instance will initialize a configured MQ broker and connect with the environment configured.

prod_obj = Producer(busHandle)
**busHandle:** Is the return value from the class MessageBus(conf). It should of type object

**Example:**
```
from cortx.utils.message_bus import Producer
prod_obj = Producer(busHandle)
````
Above code will initialize a producer object.

## Message
Before sending a Message using the Producer. One must define a message in MessageBus using message class. Message class can be imported from cortx.utils.message_bus.message package.
```
from cortx.utils.message_bus.message import Message
```

After importing a message class, can define a message with its message string topic/ message type and format of message. Below given example serves the same as described.

msg_obj = Message(msg , messageType, [msgFormatString])

**msg:** Message need to be sent. It should be of type string.

**messageType/ Topic:** messateType/ Topic in which message need to be send. This messageType should be passed at the time of configuration. Eg. Alert, Critical. It should be of type string.

**msgFormatString:** msgFormatString in which message need to be delivered. **It's optional**. Eg. 'json', 'xml', 'yaml'. It should be of type string.

**Example:**
```
msg_obj = Message("This is an emergency message from sector A", "Alert", "json")
```
## Sending Message
Once the message object is created and ready to send. We can send the message using the producer object configured before.

prod_obj.send(msg_obj)
**msg_obj:** It's a return value from the class Message(msg, messageType, messageFormat). It should be of type object.

```
prod_obj.send(msg_obj)
```
# Consumer
## Configuring Consumer
Consumer is the class where users are going to receive their subscribed topic messages. In MessageBus initialing the consumer can be done as given below.

cons_obj = Consumer(busHandle)
**busHandle:** Is the return value from the class MessageBus(conf). It should of type object

**Example:**
```
from cortx.utils.message_bus import Consumer
cons_obj = Consumer(busHandle)
```
## Subscribe
For receiving messages from the Message server in MessageBus framework one has to subscribe to a topic first and then receive the message where they are required.

subscription = cons_obj.subscribe(list_of_messageTypes, [notifier])
**topics:** It's a list of messageType for subscribing. the messageType passed here should be configured/ to be passed in config already. It should be of type list of strings ['type1', 'type2'].
**notifier:** It's a functor and optional in subscribe. It act as a notifier/filter were the user can give conditions to get notified only on some conditions/ messageType. Refer notifier section below for more details.

```
# Consumer subscribing to Alert messageType/Topic
subscription = cons_obj.subscribe(['Alert', 'Critical'], check)
```
_Note: Will see the explanation later, for what is that optional **check (functors)** argument passed_

## Receive
For receiving messages from the Message server in MessageBus framework one has to call receive method with subscription object from above step.

msg_list = cons_obj.receive(sub_obj)

sub_obj: It's a return value of class subscribe(list_of_messageType,functor). It should be of type object.

```
#Consumer started receiving messages from the message server
msg_list = cons_obj.receive(subscription)
```
Above code will return a list of received messages. Users can iterate through it to do useful things as they need.

# Notifier (Functors which passed as argument to subscribe)
Notifier is an argument to subscribe function. This is how clients can configure a notifier. In some cases users intend to be notified when messages arrive this is achieved by the setup of a notification object. Some clients can use it as a filter function so that filtered messages can be received.
In case we subscribe to multiple messageTypes but if we only want to receive messages of  Alert messageTyp this can be achieved as shown below.

def functor_name(messageType: string):
    ##your conditions here
    return result

**messageType:** Its a messageType/Topic created at the time of MessageBus configuration. It will be type of string. This function was involked and messageType argument were passed internally. User only have to do condition as per their needs.
**result:** result is a return value of functor/notifier function. It must be a type of Boolean eg. True or False.

**Example:**
```
#Define a check function as notifier/filter
def check(messageType):
    if 'Alert' in messageType :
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
form cortx.utils.message_bus.config import Config

config_dict = {
'bus': "kafka-python",
'topics': [{'name': "Alert", 'replication_factor': 3, 'policy': "Remove_on_ACK"}],
'client': [{'bootstrap_servers': 'localhost:9092'}],
'producer': [{'bootstrap_servers': 'localhost:9092'}],
'consumer': [{'bootstrap_servers': 'localhost:9092', 'auto_offset_reset': 'earliest', 'consumer_timeout_ms': 1000}]
}


def check(messageType):
    if 'Critical' in messageType :
        return True
    else:
        return False
 
def main():
    conf_obj = Config(config_dict)
    busHandle = MessageBus(conf_obj)
    prod_obj = Producer(busHandle)
 
    #Creating Message
    msg_obj = Message("Device heat seems too high", "Critical","json")
    #Sending Message
    prod_obj.send(msg_obj)
 
    cons_obj = Consumer(busHandle)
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