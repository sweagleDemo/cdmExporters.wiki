#Welcome to the cdmExporters wiki!

exporters are a way to consume data from the snapshot. 

#exporter response

the exporter response object has the following structure. 

`{
	"execution_id": "dd755d25b75030107a93b761de11a968",
	"exporter_result": {
		"paymentService-V1.0": {
			"featureToggles": {
				"paymentRefund": "disabled",
				"myPreferredPaymentMethods": "disabled"
			}
		}
	},
	"state": "success",
	"errors": [],
	"exporter_cache_key": "5D8MyAlCe3HMmJWI4LvO3g==",
	"exporter_version_id": "ec43f8a1b71030107a93b761de11a93a"
}`

when the state is "success" the exporter_result contains the actual result from the exporter logic. when the state is "error" the exporter_result object does not exist and the "errors" will contain a description of the issue. 

