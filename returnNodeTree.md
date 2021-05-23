## description

an exporter which returns the subset of the snapshot data for a given nodeName which is provided as an argument. The argument value must be passed on as stringified text. 

## notes

The response status is set to error in case the nodeName argument value is
* found multiple times
* empty
* null

The response status is set to success in case the nodeName is not found. An empty response object is provided in that case. 

## example script

the example script allows to create an exporter request, and collect the request response. The script requires 5 arguments which can either be provided as arguments on the command line, or entered interactively in run mode. 

1. the application name
2. the deployable name
3. the requested format (json, yaml, xml, ini, raw)
4. the exporter name
5. the value for the nodeName to filter on

`./exportAllData.sh app-demo-1620729866 PRD json returnNodeTree "release-1.0"`
