## description

An exporter which returns the value for a keyName in the snapshot. Unlike the [return value for a keyName at a nodeName](https://github.com/sweagleDemo/cdmExporters/wiki/returnValueForKeyAtNodeName) exporter, in this case the keyName is expected to be unique all across the snapshot data model. 

In case the provided keyName is found more than once it returns an error. 

The argument value must be passed on as stringified text. 

## notes

The response status is set to failure in case the keyName argument value is
* found multiple times
* empty
* null

The response status is set to success in case the keyName is not found. An empty response object is provided in that case. 

The keyName lookup is case sensitive.

## example script

the example script allows to create an exporter request, and collect the request response. The script requires 5 arguments which can either be provided as arguments on the command line, or entered interactively in run mode. 

1. the application name
2. the deployable name
3. the requested format (json, yaml, xml, ini, raw)
4. the exporter name
5. the value for the keyName to filter on

`./exportReturnValueForKeyName.sh app-demo-1620729866 PRD json returnValueForUniqueKeyName "dbConnectionString"`
