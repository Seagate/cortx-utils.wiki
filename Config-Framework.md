# ConfStore
## Overview
ConfStore Framework provides an easy-to-use platform which can be used to load or store configurations on a node from any backing storag (be local or distributed), reliably and efficiently. It is a common framework and agnostic to the backing storage software e.g. FileStorage, PillarStorage etc 

* PillarStorage(KvStorage)

* ConsulStorage(KvStorage)

* FileKvStorage(KvStorage)

* JsonKvStorage(FileKvStorage)

* YamlKvStorage(FileKvStorage)

## Typical list of features provided by ConfStore Framework
* Load or Store Configurations
* Python Interfaces
* KV Store Abstraction over various File or DB Storage

ConfStore Framework implements a python framework and can be consumed directly by python programs. 

## Pre-requisite
Following preparation must be done before using ConfStore framework. 

## Config Backend Storage Setup
Depending on the configuration backend you will need to setup backend storage which could be one of the following. 
File Storage (Any config file, e.g. /etc/cortx/sspl.conf)
Consul Storage 
Salt Pillar Storage 


## Working with ConfStore
### Instantiating ConfStore  
A ConfStore instance is required to maintain conf entries as shown in the example below. 

**Example:**
 
from cortx.utils.conf_store import ConfStore 
conf = ConfStore()

## Define ConfStore Backend
In order to work with ConfStore, you first need to decide and instantiate ConfStore backend using KvStore. KvStore offers a range of Configuration Backends which could be either file based or any other Key Value database based such as Consul. This is achieved merely by pointing to your configuration file or database in the form of a URL. 

KvStore(backend_url)

where the backend_url representing the backend where configuration is stored.
**Examples:** 
**File:** “file:///etc/myconf.json” 
**Consul:** “consul://server:port/<prefix>”

Example below shows method to prepare KvStore for ConfStore:
from cortx.utils.kvstore import KvStore
from cortx.utils.conf_store import ConfStore

conf = ConfStore()
conf_backend = KvStoreFactory(‘file:///etc/cortx/sspl.json’)

KvStore represents hierarchical entries in format Key Value by appending entries with “.”. For example, in the config file below, programmers can obtain the config by using keys “management.user” and “management.password” 

Sample Config:
# Sample Config entries
“management”: {
    “user”: “john” 
    “password”: “x@Dsff54”
}  

## Load Configurations
To load a configuration you will need an instance of ConfStore and execute load() interface, as shown in the example below.

ConfStore.load(index, kvStore) 
where
> index			Identifier for configuration. This could be Module ID or even any common ID. 
> KvStore			Backend for conf store.

**Example:** 
from cortx.utils.ConfStore import ConfStore
from cortx.utils.ConfStore import KVStore
 
conf = ConfStore()

# conf_backend = KvStoreFactory('file:///etc/cortx/sspl.json')
conf_backend = KvStoreFactory('consul://consule.xyz.com:5050/sspl')

conf.load(‘sspl’, conf_backend)

## Obtaining Configuration Values
ConfStore.get() interface can be used to obtain configuration values as explained below.

**ConfStore.get(index, key, default_value)**

Input Parameters:
	index		Identifier for configuration. This could be Module ID or even any common ID.
	Key		Config Key whose value needs to be obtained. 
	default_value	If key is not present, default value is returned
Returns:
	Value of the Config Key or Default Value 

**Example:**
`from cortx.utils.ConfStore import ConfStore`
`from cortx.utils.ConfStore import KVStore`
 
`conf = ConfStore()`
`conf_backend = KvStoreFactory('file:///etc/cortx/sspl.json')`
`conf.load(‘sspl’, conf_backend)`
`# Obtain values`
`user = conf.get(‘sspl’, ‘management.user’, default_value=None)`

Please note that you can have multiple ConfStore instances. However if you need a singleton instance then you can follow the example below:

Example:

`from cortx.utils.conf_store import ConfStore`
 
`class Conf:`
    `_conf = None`
    `def init(conf_file):`
        `Conf._conf = ConfStore()`
        `Conf._conf.load((‘global’, ‘file://%s’ %conf_file)`
    `def get(key):`
        `return Conf._conf.get(key)`
 
`Conf.init(‘/etc/my_module.yaml’)`
`User = Conf.get(‘management.user’, default_value=’sspl’)`

## Set Configuration Values
ConfStore.set() interface can be used to store / update config values. However you would need to use ConfStore.save() to be able to save the config back into the config backend. 

ConfStore.set(index, key, val)
Where:
> index		Identifier for configuration. This could be Module ID or even any common ID.
> key		List of keys to be set
> val		List of values 

**Example:**
 
`from cortx.utils.ConfStore import ConfStore`
`from cortx.utils.ConfStore import KVStore`
 
`conf = ConfStore()`
`conf_backend = KvStoreFactory('file:///etc/cortx/sspl.json')`
`conf.load(‘sspl’, conf_backend)`

`# Set config values`
`conf.set(‘sspl’, ‘management.user’, ‘sspl’)`
`user = conf.get(‘sspl’, ‘management.user’, ‘sspl’)`
 
## Saving Configurations
You would need to use ConfStore.save() to be able to save the config back into the config backend. 

ConfStore.save(index)
Where:
> Index	Index which needs to be saved.
**Example:**
`from cortx.utils.ConfStore import ConfStore`
`from cortx.utils.ConfStore import KVStore`
 
`conf = ConfStore()`
`conf_backend = KvStoreFactory('file:///etc/cortx/sspl.json')`
`conf.load(‘sspl’, conf_backend)`

`# Set config values`
`conf.set(‘sspl’, ‘management.user’, ‘sspl’)`
`conf.save(‘sspl’)`

Subscribing for Configuration Changes
Users of confStore can even subscribe for the changes in the configuration backend so that if someone changes configuration files, callers are notified about it. This is done with the help of callback which is called in case of changes in the configuration values. 

ConfStore.subscribe(index, action, parameters=None)

Where:
> Index 		Identifier for configuration. This could be Module ID or even any common ID.
> Action		Action to be taken when there is a change in the configuration backend. Possible values:
> 			ConfStore.ACT_RELOAD – Reload Configuration Values
> 			ConfStore.ACT_CALLBACK – Callback given function
> Parameters	In case of ACT_CALLBACK, parameters is the function reference which needs to be called back.

Example:
`from cortx.utils.ConfStore import ConfStore`
`from cortx.utils.ConfStore import KVStore`
 
`conf = ConfStore()`
`conf_backend = KvStoreFactory('file:///etc/cortx/sspl.json')`
`conf.load(‘sspl’, conf_backend)`

`# Set config values`
`conf.subscribe(‘sspl’, ConfStore.ACT_RELOAD)`

