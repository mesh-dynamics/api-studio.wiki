# What are Mesh Dynamics Listeners?

Mesh Dynamics Listeners are programs that can be integrated with the application under test to capture the API traffic at each service in Micro-services based application or in Monoliths.


# Types of Listeners

Each application/services to be tested/mocked could be different in terms of how it is deployed (Kubernetes, Dockers, native deployed behind reverse proxies etc. ) and what technology used to build (java, python, go etc.).

Depends on the deployment model and technology used in the target application, one of the following types of listeners can be picked and integrated with the target application to capture API traffic

* Envoy filters
* NGINX LUA filter
* Java Ingress Interceptors
  * Spring boot
  * Jersy
  * CXF
* Java Egress Interceptors
  * RestTemplate
  * okhttp3


# Envoy Filters

If the target application is micro-services based and deployed on Kubernetes cluster and Envoy filters is the right choice of listener. This type fo listener integration requires to deploy envoy proxy as side car containers in the pods where the application containers are running. If Istio service mesh is used in the Kubernetes cluster already then it comes with the envoy proxy as side car then it is very simple to deploy these envoy filters whenever we want to capture the API traffic.

The following link has the details on how to generate the envoy filters that needs to be deployed in the target Kubernetes cluster to enable capturing the API Traffic

https://github.com/cube-io-corp/customer_deployment/blob/master/MobileIron/README.md

If the Kubernetes cluster already has Istio mesh then the steps related to installing envoy proxy as side car can be skipped.

# NGINX LUA filter

If the target application is monolith application running behind NGIX reverse proxy then NGINX LUA filter is the right choice to capture the API traffic. This can also be used in distributed application where API traffic capture is needed only at the gateway level. This filter is based on OpenResty distribution of the NGINX proxy, if the target application is not using the OpenResty distribution then it might need to be replaced with OpenRest distribution. As the filter is written using LUA code, the OpenResty NGINX distribution needed as it can support running LUA code.

If the target application does not have the OpenResty NGINX or it has any other proxy, OpenResty NGINX with the filter can be placed as another proxy in front of the existing proxy and it can be configured to forward the traffic to application proxy. Though it introduces additional hop, it enables capturing API traffic and thereby enables regression testing, service virtualisation etc.

