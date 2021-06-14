# Deploy MeshDynamics Services

## Requirements

1. Kubernetes Cluster(tested on v1.19.7)  
2. Istio(Tested on v1.6.8)  


[`Deployment Directory`](https://github.com/cube-io-corp/meshd-complete/tree/main/deployment) contains helm chart to deploy solr, postgres and MeshDynamics services.

## Steps


1. Install Solr  
Goto [`solr Direcotry`](https://github.com/cube-io-corp/meshd-complete/tree/main/deployment/solr) and run the following command:  
```
./deploy.sh
```

2. Install Postgresql
Goto [`Postgresql direcotry`](https://github.com/cube-io-corp/meshd-complete/tree/main/deployment/postgresql) and run the deploy script:  
```
./deploy.sh
```


3. Install MeshDynamics Services
Goto [`cube direcotry`](https://github.com/cube-io-corp/meshd-complete/tree/main/deployment/cube), update the values.yaml file and run following command:  
```
helm template . | kubectl apply -f -
```
