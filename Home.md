## Welcome to the cdmExporters wiki!

exporters are a way to consume data from the snapshot. 

## exporter response

the exporter response object has the following structure. 

<img src="https://github.com/sweagleDemo/cdmExporters/blob/main/img/exporterResponse.png" alt="exporterResponse" width="400" >

when the state is "success" the exporter_result contains the actual result from the exporter logic. when the state is "error" the exporter_result object does not exist and the "errors" will contain a description of the issue. 


## example script

the example script allows to create an exporter request, and collect the request response. The script requires 4 arguments which can either be provided as arguments on the command line, or entered interactively in run mode. 

1. the application name
2. the deployable name
3. the requested format (json, yaml, xml, ini, raw)
4. the exporter name
5. the value for the nodeName to filter on

`./exportAllData.sh app-demo-1620729866 PRD json returnNodeTree "release-1.0"`