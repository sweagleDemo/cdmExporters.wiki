## Welcome to the cdmExporters wiki!

exporters are a way to consume data from the snapshot. 

## exporter response

the exporter response object has the following structure. 

<img src="https://github.com/sweagleDemo/cdmExporters/blob/main/img/exporterResponse.png" alt="exporterResponse" width="400" >

when the state is "success" the exporter_result contains the actual result from the exporter logic. when the state is "error" the exporter_result object does not exist and the "errors" will contain a description of the issue. 

