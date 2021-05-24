## welcome to the cdmExporters wiki!

Exporters are a way to consume data from the snapshot. 

## exporter response

The exporter response object has the following structure. 

<img src="https://github.com/sweagleDemo/cdmExporters/blob/main/img/exporterResponse.png" alt="exporterResponse" width="400" >

wWen the state is "success" the exporter_result contains the actual result from the exporter logic. When the state is "error" the exporter_result object does not exist and the "errors" will contain a description of the issue. 

## creating new exporter arguments

The UI is not yet available to create new arguments. For the time being create the arguments in a background script

```javascript
var exporterVersionSysId="90b07ee1b7d030107a93b761de11a937" //put here the sysId of the exporter version - you can copy paste from the URL in browser
var argName="keyName" //put here the name of the argument
var argDefaultValue="" //put here optionally a default value for the argument
var argMandatory="true" //make the argument mandatory or not

var exporterManager = new CdmExporterManager();
var exporterArgument = exporterManager.createExporterArgument(exporterVersionSysId, argName, argDefaultValue, true);
```
Note that arguments needs to be provided as a map and stringified. Example is
`"{\"keyName\":\"heapSize\",\"nodeName\":\"serviceDelivery\"}"`. When using in a cURL call the arguments must be urlEncoded. Example is `%7B%22keyName%22%3A%22heapSize%22%2C%22nodeName%22%3A%22deliveryService%22%7D`


## testing an exporter

The UI is not yet available to test run an exporter. For the time being use a background script to test run your exporter (draft or published).

```javascript
var exporterVersionSysId="90b07..937" //put here the sysId of the exporter version - you can copy paste from the URL in browser
var myExp = new CdmExporterManager().executeExporterByVersionId(exporterVersionSysId,"app-demo-1620729866","PRD","SNAP0001043","","{\"keyName\":\"dbPort\"}","json","","test");
gs.info(JSON.stringify(myExp))

```