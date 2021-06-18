# Goal 

Dynamic Injection feature can be used to dynamically change some portion of the Request during the test run of a Golden based on the values returned in the responses of earlier calls made in the same test run execution.  This document explains the API usage of the Dynamic Injection configuration. 
 
# Extraction and Injection 
 
While running a test run of a Golden, By Default, Mesh Dynamics replay driver drives the API calls from the Golden as it is. But there are cases where the requests in the Golden can’t be replayed as it is during the test run as some part of the request my not be valid as it is.  
For Example, the golden might have APIs to create a resource followed by an update of the resource created and the update call should send the id of the created resource. In this scenario, we can’t use the update call in the golden as it is during the test run because the request in the golden carries the id of the resource created during the recording, but what is expected here is to send the id of the resource created during test run and which is not known unless the test run itself is started and create resource call is replayed. 
In the above example, there is also a possibility that multiple resources can be created and updated in any order during recording. During test run, create/update of resources should be paired appropriately as in the recording to avoid updating a different resource during test run. 
To handle the above, the value of the id returned by the create resource call made during the test run should be extracted from the create resource call’s response and the same should be injected in the request in the appropriate location of the subsequent update request call made for that specific resource. 
Mesh Dynamics provides API to configure the above-mentioned extraction and injection 
 
# API Configuration  
 
To configure Dynamic Injection, following endpoint should be called 
Note that https://app.meshdynamics.io/ is sample url where the mesh dynamics server is running, Also the below api and example is for saveDynamicInjectionConfigFromJson which takes in a JSON, we also have a /api/rs/saveDynamicInjectionConfigFromCsv to upload the same config as a csv.

POST 'https://app.meshdynamics.io/api/rs/saveDynamicInjectionConfigFromJson/' 
In the body, following should be configured apart from Extract and Injection setting to identify the customer, app and the Assertions (template) version 

For a primer on Assertions, you can have a look at the [Assertion Wiki Page](https://github.com/cube-io-corp/meshd-complete/wiki/2.5-Assertions)

Also see how to upload the assertion rules and specify the versions [here](https://github.com/cube-io-corp/meshd-complete/wiki/2.5.1-How-To-:-Upload-Assertion-Rules-For-an-App)


```
"customerId": "CustomerName",
"app": "AppName", 
"version": "TemplateVersion"
```
 
 
## Extraction 
 
The following are the examples of extraction configuration. The extraction configuration should configure the HTTP method, API Path, the specific place from where the value should be extracted and finally the variable name where the extracted value should be stored. 

```
"extraction": [ 
{ 
  "method": "POST", 
  "apiPath": "api/v1/relationships/", 
  "name": "${Golden.Response: /body/id}_relationship", 
  "value": "${TestSet.Response: /body/id}" 
}, 
{ 
  "method": "POST", 
  "apiPath": "api/v1/solutions/", 
  "name": "${Golden.Response: /body/id}_solution", 
  "value": "${TestSet.Response: /body/id}" 
} 
]
``` 

In the above example, the value of the name attribute is used as variable name and this needs to be configured carefully, in the above case, "${Golden.Response: /body/id}_relationship" will create the variable name where “_relationship” is the static part of the variable name and “{Golden.Response: /body/id}” is the dynamic part. 
The dynamic part is extracted from the Golden’s Response indicated by “Golden.Response:” and “/body/id” tells, where in the Golden’s response the value should be picked for the dynamic part of the variable name. In this case it picks from body and from the attribute with name “id”. 
So, when the POST call to path api/v1/relationships is picked from the golden for test run, it will first extract the value of the attribute “id” from the response, from the golden for that specific request and replace the dynamic part of the variable name. If the “id” value in the Golden’s reponse is “xyz” then the variable name will be “xyz_relationship” 
This dynamic variable naming plays a key role in maintaining the interdependency between calls during the test run though multiple such interdependent calls are interleaved. 
The next important configuration parameter is the “value” attribute. In the following example it is configured as “value": "${TestSet.Response: /body/id}” for the path "api/v1/relationships/". This configuration is used to assign the value for the variable created earlier (ie xyz_relationship). "TestSet.Response “ in the config says that the value has to be taken from the response of the call being made by the test run and “/body/id” indicates that id attribute’s value from the response body of the current test run’s call. So, during the test run if the “id” value is returned as “abc” then the it will result in an assignment like xyz_relationship = abc 
 
Dynamic portion of the variable can be defined using any Golden API’s request/response and can be taken from body, header and path, similarly value can be taken from any API’s request/response from the test run 
 
## Injection 
Injection configuration defines which extracted variable’s value should be injected into which part of the request in the test run.  
In the following example, the first injection configuration says, whenever there is a POST call to the API path “api/v1/solutions/”, in the request body, look for the attribute “relationship”  (by configuring the value  “/body/relationship"  in the jsonPath) and inject the value from the variable with the name “${Golden.Request: /body/relationship}_relationship”. In the variable name, the dynamic portion “Golden.Request: /body/relationship” indicates that it should pick the current request that is going to be called in the test run which is picked from Golden and get the value of the attribute “relationship” from the request body. 
By doing the above, the request body during test run is modified appropriately with dynamic value to make the interdependency between calls to work as expected 

```
"injection": [ 
{ 
  "method": "POST", 
  "apiPaths": [ 
  "api/v1/solutions/" 
], 
  "jsonPath": "/body/relationship", 
  "name": "${Golden.Request: /body/relationship}_relationship" 
}, 
{ 
  "method": "GET", 
  "apiPaths": [ 
  "api/v1/task-phases/" 
], 
  "jsonPath": "/queryParams/solution/0", 
  "name": "${Golden.Request: /queryParams/solution/0}_solution" 
}, 
{ 
  "method": "POST", 
  "apiPaths": [ 
    "api/v1/tasks/" 
  ], 
  "jsonPath": "/body/solution", 
  "name": "${Golden.Request: /body/solution}_solution" 
} 
] 
```

Here is a complete example of the dynamic injection call 
curl --location --request POST 'https://app.meshdynamics.io/api/rs/saveDynamicInjectionConfig/' \ 
--header 'Content-Type: application/json' \ 
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJNZXNoREFnZW50VXNlckBnb3Byb250by5pbyIsInJvbGVzIjpbIlJPTEVfVVNFUiJdLCJ0eXBlIjoicGF0IiwiY3VzdG9tZXJfaWQiOjc5NiwiaWF0IjoxNTk0MTk2MzIxLCJleHAiOjE5MDk1NTYzMjF9.jQuntH--B-owUPnNW_rSwwtaXCQtrHRh4wA4xpAaTDw' \ 
--data-raw '{ 
    "customerId": "Pronto", 
    "app": "ProntoApp", 
    "version": "ProntoDynamicInject", 
    "extraction": [ 
        { 
            "method": "POST", 
            "apiPath": "api/v1/relationships/", 
            "name": "${Golden.Response: /body/id}_relationship", 
            "value": "${TestSet.Response: /body/id}" 
        }, 
        { 
            "method": "POST", 
            "apiPath": "api/v1/solutions/", 
            "name": "${Golden.Response: /body/id}_solution", 
            "value": "${TestSet.Response: /body/id}" 
        } 
    ], 
    "injection": [ 
        { 
            "method": "POST", 
            "apiPaths": [ 
                "api/v1/solutions/" 
            ], 
            "jsonPath": "/body/relationship", 
            "name": "${Golden.Request: /body/relationship}_relationship" 
        }, 
        { 
            "method": "GET", 
            "apiPaths": [ 
                "api/v1/task-phases/" 
            ], 
            "jsonPath": "/queryParams/solution/0", 
            "name": "${Golden.Request: /queryParams/solution/0}_solution" 
        }, 
        { 
            "method": "POST", 
            "apiPaths": [ 
                "api/v1/tasks/" 
            ], 
            "jsonPath": "/body/solution", 
            "name": "${Golden.Request: /body/solution}_solution" 
        } 
    ] 
}' 
 
Dynamic URL example 
 
Here is another example where the injection config is used to form the URL dynamically during the test run 
 
curl --location --request POST 'https://app.meshdynamics.io/api/rs/saveDynamicInjectionConfig/' \ 
--header 'Content-Type: application/json' \ 
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJNZXNoREFnZW50VXNlckBtZXNoZHluYW1pY3MuaW8iLCJyb2xlcyI6WyJST0xFX1VTRVIiXSwidHlwZSI6InBhdCIsImN1c3RvbWVyX2lkIjoxLCJpYXQiOjE1ODMwNTE3MTUsImV4cCI6MTg5ODQxMTcxNX0.x-rv85kWj--rwTmz49ffirfgrdIh-2j4w7AWpb5uE4g' \ 
--data-raw '{ 
    "customerId": "CubeCorp", 
    "app": "CourseApp", 
    "version": "CourseIdInject", 
    "extraction": [ 
        { 
            "method": "POST", 
            "apiPath": "meshd/courses", 
            "name": "${Golden.Response: /body/id}_course", 
            "value": "${TestSet.Response: /body/id}" 
        }, 
        { 
            "method": "POST", 
            "apiPath": "meshd/courses/.+/students", 
            "name": "${Golden.Request: /pathSegments/2}_courseStudent", 
            "value": "${TestSet.Response: /pathSegments/2}" 
        }, 
        { 
            "method": "POST", 
            "apiPath": "meshd/courses/.+/students", 
            "name": "${Golden.Response: /body/id}_student", 
            "value": "${TestSet.Response: /body/id}" 
        } 
    ], 
    "injection": [ 
        { 
            "method": "GET", 
            "apiPaths": [ 
                "meshd/courses/.+" 
            ], 
            "jsonPath": "/pathSegments/2", 
            "name": "${Golden.Request: /pathSegments/2}_course" 
        }, 
        { 
            "method": "GET", 
            "apiPaths": [ 
                "meshd/courses/.+/students/.+" 
            ], 
            "jsonPath": "/pathSegments/4", 
            "name": "${Golden.Request: /pathSegments/4}_student" 
        }, 
        { 
            "method": "GET", 
            "apiPaths": [ 
                "meshd/courses/.+/students/.+" 
            ], 
            "jsonPath": "/pathSegments/2", 
            "name": "${Golden.Request: /pathSegments/2}_courseStudent" 
        }, 
        { 
            "method": "POST", 
            "apiPaths": [ 
                "meshd/courses/.+/students" 
            ], 
            "jsonPath": "/pathSegments/2", 
            "name": "${Golden.Request: /pathSegments/2}_courseStudent" 
        } 
    ] 
}' 
 