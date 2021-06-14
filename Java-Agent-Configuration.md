# **Agent Config Parameters**

Java agent running in the client application polls the MeshD server and fetches certain config parameters for its functioning. 
This details each of the parameters and the values they can take. 
The config is registered with the MeshD service for a particular `<Customer, App, Service, Instance>` tuple and when the agent queries for that particular tuple, the server returns the latest version of the registered config. The general structure of the agent config is of the following form:

      {
      	"io": {
      		"md": {
      			"customer": "customer",
      			"app": "app",
      			"instance": "prod",
      			"servicename": "wrapper",
      			"service": {
      				"endpoint": "https://demo.dev.cubecorp.io/api/"
      			},
      			"recorder": "ProxyBatchRecorder",
      			"authtoken": "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJNZXNoREFnZW50VXNlckBjdWJlY29ycC5pbyIsInJvbGVzIjpbIlJPTEVfVVNFUiJdLCJ0eXBlIjoicGF0IiwiY3VzdG9tZXJfaWQiOjMsImlhdCI6MTU4OTgyODI4NiwiZXhwIjoxOTA1MTg4Mjg2fQ.Xn6JTEIAi58it6iOSZ0G7u2waK6a_c-Elpk_cpWsK9s",
      			"read": {
      				"timeout": 100000
      			},
      			"connect": {
      				"timeout": 100000,
      				"retries": 3
      			},
      			"intent": "normal",
      			"pollingconfig": {
      				"delay": 25,
      				"pollserver": true,
      				"retrycount": 3
      			},
      			"samplerconfig": {
      				"type": "simple",
      				"accuracy": 1000,
      				"rate": 0
      			},
      			"sampler": {
      				"veto": false
      			},
      			"performance": {
      				"test": false
      			},
      			"mock": {
      				"services": [
      					"a",
      					"b",
      					"c",
      					"d"
      				]
      			},
      			"disruptor": {
      				"size": 16384,
      				"output": {
      					"type": "stdout",
      					"file": {
      						"name": "/var/log/event.log",
      						"maxsizebytes": 10000000,
      						"backupnumber": 10000
      					}
      				},
      				"event": {
      					"memory": {
      						"buffer": {
      							"size": 100
      						}
      					}
      				}
      			},
      			"nodeselectionconfig": {
      				"type": "adaptive",
      				"accuracy": 1000,
      				"fieldCategory": "paramsMap",
      				"attributes": [{
      						"field": "datacenter",
      						"value": "DC1",
      						"rate": 0.9
      					},
      					{
      						"field": "datacenter",
      						"value": "other",
      						"rate": 0.3
      					}
      				]
      			},
      			"logger": {
      				"enable": true,
      				"uri": "wss://logcollector.dev.cubecorp.io/api/logStore",
      				"level": "debug"
      			}
      		}
      	}
      }


We will take a look at each of the parameters and what purpose they serve. The full path of the json is used for each parameter.

1. `io.md.customer` - Name of the customer registered.
1. `io.md.app` - Name of the app for which this config is for.
1. `io.md.instance` - Name of the cluster instance [for ex : Dev,Prod, etc.]
1. `io.md.serviceName` - Name of the service under test [during record/replay]
1. `io.md.service.endpoint` - MeshD server endpoint.
1. `io.md.recorder` - Takes either ConsoleRecorder/ProxyBatchRecorder as the values. 
ConsoleRecorder is when the captured request/response is written to local logs which will then be shipped by a Fluentd daemon running in the system. ProxyBatchRecorder is when the captured request/response is directly sent to the MeshD servers. You can check the section for Fluentd setup if that mode is preferred. Otherwise, provide ProxyBatchRecorder as the value.
7.  `io.md.authtoken` - API token required by the client agent to make calls to the MeshD server. Refer to API token generation on how to get this token.
8.  `io.md.read.timeout` - Read timeout for the client in milliseconds.
9.  `io.md.connect.timeout` - Connect timeout for the client in milliseconds.
10. `io.md.connect.retries` - Number of retries to be attempted by the client.
11. `io.md.intent` - Normal/Record/Mock. 
                   When set to Normal, the agent will not capture any request/response data.
                   When set to Record, the agent will act in record mode and capture all the request/response data.
                   When set to Mock, the agent will redirect the calls to MeshD server to fetch the mock data.
12. `io.md.pollingconfig.delay` - How often the client should poll the MeshD server for updates to agent config. Specified in seconds.
13. `io.md.pollingconfig.pollserver` - true/false. Should the agent poll the server or not. This may be used to temporarily disable the agent from polling the server.
14. `io.md.pollingconfig.retrycount` - Number of times to retry to the MeshD server to fetch the config data.
15. `io.md.samplerconfig.*` - There are multiple sampling strategies available to sample the captured request/response. You can verify the sampling section on different values and how to set them up.
16. `io.md.sampler.veto` - true/false. This is useful if a particular service should sample the data no matter what the upstream service has chosen to do. Please note that if an upstream service [for ex: gateway service] decides to not sample a request, all the subsequent downstream services also don't sample. This flag can be used to override that.
17. `io.md.performance.test` - true/false. This is to check if a performance test is being done in the path of the data capture.
18. `io.md.mock.services` - An array to represent the services list that needs to be mocked for the outgoing calls from this service under test. This config is used when the intent is in mock.

    `io.md.disruptor` - lmax disruptor parameters. This is used to buffer the request/response before pushing it to MeshD server.
19. `io.md.disruptor.size` - Ringbuffer size. Specified in bytes.
20. `io.md.disruptor.output.type` - stdout/file. Should the request/response be printed out to console or written to a file.
21. `io.md.disruptor.file.name` - If the output type is file, the following parameters are used. File location to write to.
22. `io.md.disruptor.maxsizebytes` - Max size of the file in bytes.
23. `io.md.disruptor.backupnumber` - Number of latest log files to keep as backup. The other log files are purged.
24. `io.md.disruptor.event.memory.buffer.size` - Memory alloted to store event in memory.
25. `io.md.nodeselectionconfig.*` - This is again same as samplerconfig parameter. This is used if the agent is running in multiple instances, and data should be captured only from certain instances. 

    `io.md.logger` - These config parameters are related to capturing the agent logs and shipping to MeshD server for further analysis.
26. `io.md.logger.enable` - true/false. Whether to enable logging or not.
27. `io.md.logger.uri` - WebSocket URI to which the logs need to be forwarded to.
28. `io.md.logger.level` - Log levels that should be captured.

When the agent starts the first time, the agent should know where MeshD server is running to fetch the config details. For that the following parameters need to be set as System Environment Variables:

    io.md.customer - CubeCorp
    io.md.app - CourseApp
    io.md.servicename - course
    io.md.instance - test
    io.md.authtoken - Bearer <token>
    io.md.service.endpoint - https://demo.dev.cubecorp.io/api/


# Config Registration

Agent config should be registered with MeshD server before the agent can fetch it. In order to register the agent config [RECORD mode], you can use the following curl command. Please note that https://demo.dev.cubecorp.io/api -  is a sample MeshD server URL.

    curl -X POST \
          https://demo.dev.cubecorp.io/api/cs/storeAgentConfig \
          -H 'Content-Type: application/json' \
          -H 'cache-control: no-cache' \
          -H 'Authorization: Bearer <token>' \
          -d '{
              "customerId":"CubeCorp",
              "app":"CourseApp",
              "instanceId" : "test",
              "service":"course",
              "tag" : "RecordCourse",
              "configJson" :
              {
                  "type" : "AgentConfig",
                  "config": "{\"io\":{\"md\":{\"service\":{\"endpoint\":\"https://demo.dev.cubecorp.io/api/\"},\"authtoken\":\"Bearer <token>\",\"recorder\":\"ProxyBatchRecorder\", \"read\":{\"timeout\":100000},\"connect\":{\"timeout\":100000,\"retries\":3},\"intent\":\"record\",\"samplerconfig\":{\"type\":\"simple\",\"accuracy\":1000,\"rate\":1},\"sampler\":{\"veto\":false},\"disruptor\":{\"size\":16384,\"output\":{\"type\":\"file\",\"file\":{\"name\":\"/Users/ashoke/walmart/iqs-md-log\",\"maxsizebytes\":25000000,\"backupnumber\":5}},\"event\":{\"memory\":{\"buffer\":{\"size\":100}}}},\"nodeselectionconfig\":{\"type\":\"simple\",\"accuracy\":1000,\"rate\":1}}}}"
              }
          }'

tag - this is used to allow setting active tag when there are multiple configs/to switch between record/replay modes.

Similarly, for [REPLAY mode], can use the following config:

    curl -X POST \
          https://demo.dev.cubecorp.io/api/cs/storeAgentConfig \
          -H 'Content-Type: application/json' \
          -H 'cache-control: no-cache' \
          -H 'Authorization: Bearer <token>' \
          -d '{
              "customerId":"CubeCorp",
              "app":"CourseApp",
              "instanceId" : "test",
              "service":"course",
              "tag" : "ReplayCourse",
              "configJson" :
              {
                  "type" : "AgentConfig",
                  "config": "{\"io\":{\"md\":{\"service\":{\"endpoint\":\"https://demo.dev.cubecorp.io/api/\"},\"authtoken\":\"Bearer <token>\",\"recorder\":\"ProxyBatchRecorder\",\"read\":{\"timeout\":100000},\"connect\":{\"timeout\":100000,\"retries\":3},\"intent\":\"mock\",\"samplerconfig\":{\"type\":\"simple\",\"accuracy\":1000,\"rate\":1},\"sampler\":{\"veto\":false},\"disruptor\":{\"size\":16384,\"output\":{\"type\":\"file\",\"file\":{\"name\":\"/Users/ashoke/walmart/iqs-md-log\",\"maxsizebytes\":300000000,\"backupnumber\":5}}},\"nodeselectionconfig\":{\"type\":\"simple\",\"accuracy\":1000,\"rate\":1},\"mock\":{\"services\":[\"student\",\"class\"]}}}}"
              }
          }'

For [NORMAL mode], can use the following config:

    curl -X POST \
          https://demo.dev.cubecorp.io/api/cs/storeAgentConfig \
          -H 'Content-Type: application/json' \
          -H 'cache-control: no-cache' \
          -H 'Authorization: Bearer <token>' \
          -d '{
              "customerId":"CubeCorp",
              "app":"CourseApp",
              "instanceId" : "test",
              "service":"course",
              "tag" : "NormalCourse",
              "configJson" :
              {
                  "type" : "AgentConfig",
                  "config": "{\"io\":{\"md\":{\"service\":{\"endpoint\":\"https://demo.dev.cubecorp.io/api/\"},\"authtoken\":\"Bearer <token>\",\"recorder\":\"ConsoleRecorder\",\"read\":{\"timeout\":100000},\"connect\":{\"timeout\":100000,\"retries\":3},\"intent\":\"normal\",\"samplerconfig\":{\"type\":\"simple\",\"accuracy\":1000,\"rate\":1},\"sampler\":{\"veto\":false},\"nodeselectionconfig\":{\"type\":\"simple\",\"accuracy\":1000,\"rate\":1}}}}"
              }
          }'

To switch between Record/Replay/Normal, set the active tag appropriately. You can store the below shell script and run it.

    echo "Enter tag name"
    read TAG_NAME

    RESPONSE="$(curl -X POST \
              https://demo.dev.cubecorp.io/api/cs/setCurrentAgentConfigTag \
              -H 'Content-Type: application/json' \
              -H 'cache-control: no-cache' \
              -H 'Authorization: Bearer <token>' \
              -d '{
                  "customerId":"CubeCorp",
                  "app":"CourseApp",
                  "instanceId":"test",
                  "service":"course",
                  "tag":"'$TAG_NAME'"
              }' )"

    echo $RESPONSE

          
# Versioning
You can save multiple configs and versioning is used whenever `<Customer, App, Service, Instance, Tag>` tuple is already present. The agent will always get the latest version saved.
