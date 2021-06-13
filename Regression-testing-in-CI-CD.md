API Studio exposes REST APIs to run regression test suites to support automating the test run as part of build pipelines in CI/CD environment.

To help speeding up the regression test integration in CI/CD build pipeline, a script template is available in the following location

https://github.com/cube-io-corp/meshd-complete/tree/main/utils/ci-cd/replay_ci_cd_template.sh

The script takes care of the following

> 1. A config json to run multiple test suites together
> 2. Pre-Hooks and Post-Hooks to run any script at before/after the overall regression run and also at each test suite level. It helps running any initialisation/setup work at the beginning or cleanup/teardown at the end.
> 3. Ability to include and exclude API paths in the test suite
> 4. Runs the test suite and do analysis and returns the status code to pass/fail the build
> 5. Sends the report as email to the configured recipients

# Configuration options

Following is a sample configuration json. It is an array of arrays where top level array contains an array where each array element contains a set of json objects representing golden (ie. test suites) that are grouped in such a way that a common pre-hook and post-hook scripts can be executed before and after running the set of test suites.

pre-hook and post-hook can be any valid executable command/script in the target environment that triggers the regression test suite. In this below example, it is just calling "echo" command for brevity


```json
[
  [
    {"prehook": ["echo hi"]},
    {
      "goldenname": "moviebook-1261",
      "paths": ["minfo/listmovies", "minfo/liststores"],
      "excludePath": true
    },
    {
      "goldenname": "moviebook-1259",
      "paths": ["minfo/listmovies", "minfo/liststores"],
      "excludePath": true
    },
    {"posthook": ["echo bye"]}
  ],
  [
    {"prehook": ["echo hi2"]},
    {
      "goldenname": "moviebook-1258",
      "paths": ["minfo/listmovies", "minfo/liststores"],
      "excludePath": true
    },
    {"posthook": ["echo bye2"]}
  ]
]
```

the "paths" attribute tells the meshd server about what all API Paths to be executed as part of regression suite, if "excludePath" is set to true then it works opposite ie. it executes all the APIs except the paths specified in the "paths" attribute

# Variable in the Script

The replay_ci_cd_template.sh is only a template file, it can't be used as it is. There are bunch of variable that needs to be set with appropriate values as given below

```
REPLAY_ENDPOINT - This is the endpoint through which the target application, to be tested, should be reached from the mesh server
CUBE_ENDPOINT - This is the endpoint where the meshd server is running, running of the test suite will be initiated by calling the meshd API running at this endpoint
CUSTOMERID - This is the name of the customer, in meshd server the customer account should have been created with this name
APP - This is the name of the target application, this should match with the application name in the meshd server
INSTANCE_ID - This is the name of the test environment, this should match with the instance name configured with the interceptors for capturing traffic
USER_ID - This is the user account id that will be shown in the reports as to who ran this test suite
AUTH_TOKEN - This is the API token to be used to make calls to meshd server. Refer https://github.com/cube-io-corp/meshd-complete/tree/main/utils/token-generator/APITokenGenerator for more details
SERVICE - This is the name of the gateway service whose APIs will be called while running the test suite. This should match with the service name used to capture API Traffic for recording
SENDGRID_API_KEY - The script uses send grid account to send the email notification. This is the API key to be used to call send grid API
```