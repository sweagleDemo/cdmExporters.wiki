## description

An exporter which returns the value for a keyName which is part of a node in the snapshot. The provided keyName can either be directly defined to the provided nodeName, or somewhere lower in the data model to one of the children of the nodeName. The difference with [return value for a unique keyName](https://github.com/sweagleDemo/cdmExporters/wiki/returnValueForUniqueKey) exporter is that the keyName only needs to be unique within the subtree of the provided nodeName. 

The keyName NodeName combination is expected to be unique in the snapshot. In case the provided keyName NodeName combination is found more than once it returns an error. 

The argument values must be passed on as stringified (or urlEncoded text). 

## notes

The response status is set to failure in case
* the keyName nodeName combination is found multiple times
* either 1 or both of the arguments are either empty or NULL

The response status is set to failure in case the keyName nodeName combination is not found. An empty response object is provided in that case. 

The keyName and nodeName lookup is case sensitive.

## example script

the example script allows to create an exporter request, and collect the request response. The script requires 5 arguments which can either be provided as arguments on the command line, or entered interactively in run mode. 

1. the application name
2. the deployable name
3. the requested format (json, yaml, xml, ini, raw)
4. the exporter name
5. the value for the keyName to filter on
6. the value for the nodeName to filter on

`./exportReturnValueForKeyName.sh app-demo-1620729866 PRD json returnValueForUniqueKeyName "dbConnectionString" "release-1.0"`
