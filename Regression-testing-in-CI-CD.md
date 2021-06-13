API Studio exposes REST APIs to run the regression test suite to enable supporting automating the test run as part of build pipelines in CI/CD environment.

To help speeding up the regression test run integration in CI/CD build pipeline, the script template available in the following location can be used

https://github.com/cube-io-corp/meshd-complete/tree/main/utils/ci-cd/replay_ci_cd_template.sh

The script takes care of the following

> 1. A config json file to run multiple test suites together
> 2. Pre-Hooks and Post-Hooks at the overall regression and at each test suite level. It helps running any initialisation/setup work at the beginning or cleanup/teardown at the end.
> 3. Ability to include and exclude API paths in the test suite
> 4. Runs the test suite and do analysis and returns the status code to pass/fail the build
> 5. Sends the report as email

# Configuration options

The following is a sample configuration json. It is an array of arrays where top level array contains an array where each array element contains a set of json objects representing golden (ie. test suites) that are grouped in such a way that a common pre-hook and post-hook scripts can be executed before and after running the set of test suites respectively.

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

the "paths" attribute tells the meshd server about what all API Paths are to be executed as part of regression suite, if "excludePath" is set to true then it works opposite ie. it executes all the APIs except the paths specified in the "paths" attribute