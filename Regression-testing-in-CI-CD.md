API Studio exposes REST APIs to run the regression test suite to enable supporting automating the test run as part of build pipelines in CI/CD environment.

To help speeding up the regression test run integration in CI/CD build pipeline, the script template available in the following location can be used

https://github.com/cube-io-corp/meshd-complete/tree/main/utils/ci-cd/replay_ci_cd_template.sh

The script takes care of the following

> 1. A config json file to run multiple test suites together
> 2. Pre-Hooks and Post-Hooks at the overall regression and at each test suite level. It helps running any initialisation/setup work at the beginning or cleanup/teardown at the end.
> 3. Ability to include and exclude API paths in the test suite
> 4. Runs the test suite and do analysis and returns the status code to pass/fail the build
> 5. Sends the report as email

# Config section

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