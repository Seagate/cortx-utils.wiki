# Validation Framework
## Overview
Validation Framework offers an infrastructure and collection of checks for various things in the system. While performing activities on the system, these simple checks can be invoked to ensure that preconditions are met before any operation is performed on the system. The checks include the following 
* Network Connectivity 
* Service Status
* Storage Connectivity 
* System Health 
* etc. 

## Using Validation Framework
There are two ways the validations can be invoked. 
* Command line 
* Python APIs

## Validation Framework CLI
Below are the list of validation commands. Callers must check the return code of the command to know the result. Non Zero return code indicates, validation failed. Output of the command can be referred for the reasons of the failure. 

`
$ validate network connectivity <ip1> <ip2> <ip3> <ip4>
`

## Validation Framework Python API
Below are the list of validation classes and interfaces. 
* v_network.NetworkV
** validate_connectivity(ip_list) 


