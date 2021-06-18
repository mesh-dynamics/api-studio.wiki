# What are Context Propagation Rules

While executing the meshd Test Suite, the REST APIs requests that are part of the Test Suite are called with the static data stored as part of the Request in the Test Suite. In other words, the values of the headers, parameters and body of the Request are picked from the stored Request in the Test Suite and sent as it is by default when the Test Suite is executed.

The above behaviour may not be fine in all use cases. Often there are cases where the values in the Request might need to be supplied dynamically and these dynamic values might need to be picked from the Response of the earlier REST API calls made as part of the Test Suite execution.

Here is an example use case where a user group is created and a user is added as a member to the group

``POST /api/groups - This is an API to create user group and the response is expected to have the group id something like below``

``` 
    {
      id : 2,
      ...
      ...
    }
```

The subsequent request below carries the group id in the API Path 

``POST /api/groups/2/memebers``

In Test Suite, if the membership add API call is stored with API Path with group id as 1, it can't be used as it is while executing the Test Suite as the id of the group might be different during the test run (example: 2 as above), so it has to dynamically fetched from the response of the group Create API instead of using the static value from the stored API requests in the Test Suite.

So the context of the prior REST API call's response has to be propagated to the subsequent REST API request wherever appropriate and these are configured using rules called context propagation rules.


# Context Propagation rules format

Context propagation rules can be expressed in either json format or in CSV format. The following are the main attributes of a context propagation rule

|Field | Description |
|-- | -- |
| **Extraction API Path** | This is the API Path of the API Request whose Response is where the context values should be extracted from |
| **Extraction JSON Path** | This is the JSON Path of the json returned by REST API. The value in this JSON Path is used as the context value to be propagated |
| **Extraction Method** | This is the HTTP method of the Extraction API Path |
| **Injection API Path** | This is the API Path of the API Request to which the extracted context value should be injected |
| **Injection JSON Path** | This is the JSON Path representing where in the API Request the extracted context value to be injected |
| **Injection Method** | This is the HTTP method of the Injection API Path |
 

## Example JSON format

The following json format can be used to define the rules. Here the cusotmerId, app and version are used to uniquely identify this rule configuration. Extraction and Injection contains the array of json objects having the attributes as described in the above table. "name" is an additional attribute used to give a variable name to store the extracted context value 

```
{
    "version": "DefaultMovieInfo",
    "customerId": "CubeCorp",
    "app": "MovieInfo",
    "extraction": [
        {
            "apiPath": "minfo/login",
            "method": "POST",
            "name": "login_token",
            "value": "${TestSet.Response: /body/token}"
        }
    ],
    "injection": [
        {
            "apiPaths": [
                "minfo/getMovieList"
            ],
            "jsonPath": "/hdrs/authorization/0",
            "injectAllPaths": false,
            "method": "GET",
            "name": "login_token"
        }
    ]
}
```

## Example CSV format

The following table shows an example of CSV format, there are serval fields in this format other than the 6 fields described above. Those extra fields can be ignored, the values of those fields are auto generated during the learning of the rules. Learning of rules are explain in the subsequent section

|overallScore|refValue(s)|ext_apiPath|ext_jsonPath|ext_method|inj_apiPath|inj_jsonPath|inj_method|valueCountScore|valueQualityScore|extractionMethodScore|extractionUniquenessScore|
|-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
|||minfo/login|/body/token|POST|minfo/getMovieList|/hdrs/authorization/0|GET|

# Learning Context Propagation rules

In applications where there are 100 of API with dependencies with one another, capturing the API Traffic and running them as it is as a Test Suite does not work. It requires configuration of context propagation rules. But manually configuring huge number of rules will be time consuming. To solve this problem, meshd API Studio has feature that takes in a Test Suite and analyse the same and learn the context probation rules automatically and gives them as CSV file.

As meshd does not know anything about the application behaviour, the learning results may not be accurate, but it gives ranking for each rule based on the confidence of the learned rule and sorts it. These rules can be reviewed and modified as appropriate and finally the same be can be applied. This is much more faster than manually configuring the rules.

Here is how the learning of the rules can be done. In the below screenshot, select the Test Suite from the first drop down, this is the test suite that will be analysed to learn the rules. And in the second drop down, select the appropriate service ie. The APIs requests from this service will be sent to target application during the test run, this is called gateway service. The APIs of the other services are called internally from gateway directly or through some other services. For learning only the gateway service should be chosen as the Test suite needs to propagate context only for the gateway service.

![](https://github.com/cube-io-corp/meshd-complete/blob/main/wiki-images/context_prog_settings.png)

Once the Test Suite and the gateway service are selected, hitting the Learn button will generate a CSV file with all the learned context propagation rules. The 6 basic attributes of the CSV are discussed in the earlier sections and here are the details about the remaining fields


|Field | Description |
|-- | -- |
|overallScore|This is the overall score given for this rule, higher the score higher the probability of this rule being valid|
|refValue(s)|These are the list of values that supports this rule that links the APIs through this Extraction/Injection pair|
|valueCountScore|This score is calculated based on the number of values supporting this rule |
|valueQualityScore|This score is calculated based the reference values, for example, string with spaces will have lesser score than alphanumeric values without space |
|extractionMethodScore|This is calculated based on the HTTP Method of the extraction API, POST will have higher score |
|extractionUniquenessScore|This indicates how rare is the reference value used to identify this rule. This score is lower for reference values with a lot of occurrences.|


The generated CSV files should be reviewed based on the application knowledge and remove any invalid rules from the CSV and finally upload the modified CSV files through upload button in the screen to apply the rules.

Once the rules are applied then any subsequent Test Suite execution (existing Test Suite or New Test Suite) will use these rules to modify the Requests with appropriate values during the Test Run