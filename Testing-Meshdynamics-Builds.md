# Testing Framework

This Wiki contains steps to run regression test on MeshDynamics builds.

## Requirements

1. Kubernetes Cluster  
2. Istio  
3. Solr  
4. Postgres  

## Testing framework will do the following things:  
1. Setup MeshDynamics services.  
2. Setup Moviebook sample app.  
3. Setup Sprintboot sample app.  
4. Run tests against both sample apps.

## Steps  
[`Testing directory`] contains scripts to setup and run MeshDynamics tests.  

1. Edit [`moviebooktest.sh`](https://github.com/cube-io-corp/meshd-complete/blob/main/deployment/testing/moviebooktest.sh) script and update variables in `generate_config_file` function accordingly.  
2. Edit [`eventPathTest.sh`](https://github.com/cube-io-corp/meshd-complete/blob/main/deployment/testing/eventPathTest.sh) script and update varibales in `main` function.  
3. Run [`moviebooktest.sh`](https://github.com/cube-io-corp/meshd-complete/blob/main/deployment/testing/moviebooktest.sh) script.  
```
./moviebooktest.sh
```

This will setup sample apps and Mesh Dynamics services and run tests against moviebook app and test envoy filter based recording.  
Script will exit with non-zero exit code if test fails.  

4. Run Edit [`eventPathTest.sh`](https://github.com/cube-io-corp/meshd-complete/blob/main/deployment/testing/eventPathTest.sh) script  
```
./eventPathTest.sh
```  
This will run tests against sprintboot application and test interceptor based recording.
Script will exit with non-zero exit code if test fails.  
It will delete the namespace created for running test and release all other resources before exiting.

