## description

an exporter which returns the subset of the snapshot data for a given nodeName which is provided as an argument. The argument value must be passed on as stringified text. 

## notes

The response status is set to error in case the nodeName argument value is
* found multiple times
* empty
* null

The response status is set to success in case the nodeName is not found. An empty response object is provided in that case. 

![exporterResponse object](https://github.com/sweagleDemo/cdmExporters/blob/main/img/exporterResponse.png)
