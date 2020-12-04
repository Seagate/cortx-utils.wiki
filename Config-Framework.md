# ConfStore
This class is responsible for loading {key,values} in the key store for persistent storage. This class contains a {key,value} store (kvstore) -> is sub classed by different types of storage classes these storage classes can be following

* PillarStorage(KvStorage)

* ConsulStorage(KvStorage)

* FileKvStorage(KvStorage)

* JsonKvStorage(FileKvStorage)

* YamlKvStorage(FileKvStorage)

## confStore Load
confStore.Load(index, kvStore)
This function takes argument index and kvStore and loads the {key,values} to the memory.

## Set index
Set(index, k[], v[])
This function set the {key, value} representation to the given index.

## Get index
Get(index, k[], v[])
This function get the kvstore representation from the given index.

## Save index
Save()

## Copy index
Copy(index1, index2)
This function copy's the kvstore represented by one index to another index.

## Merge index
Merge(index1, index2, [hint])
This function merges the kvstore represented by one index to another. Incase of conflict between keys the hint is used as a guide while merging. 