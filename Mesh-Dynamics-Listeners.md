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

If the target application is micro-services based and deployed on Kubernetes cluster then Envoy filters is the right choice of listener. This type of listener integration requires Kubernetes cluster to deploy envoy proxy as side car containers in the pods where the application containers are running. If Istio service mesh is used in the cluster already then it already comes with the envoy proxy as side car then it is very simple to deploy these envoy filters whenever capturing of the API traffic required

The following link has the details on how to generate the envoy filters and deploy them in the target Kubernetes cluster to enable capturing the API Traffic. By default, the filters are generated for all services to capture the traffic from all services in the cluster but this can be controlled by modifying the template/services files

https://github.com/cube-io-corp/meshd-complete/tree/main/interceptors/envoy

If the Kubernetes cluster already has Istio mesh then the steps related to installing envoy proxy as side car can be skipped.

Deployed envoy filters enables the ability to capture the API traffic. For actual recording and replay of the traffic requires the recording and running test suite to be started through UI/API. Please refer the respective sections for the specific steps.

# NGINX LUA filter

If the target application is monolith application running behind NGIX reverse proxy then NGINX LUA filter is the right choice to capture the API traffic. This can also be used in distributed applications where API traffic capture is needed only at the gateway level. This filter is based on OpenResty distribution of the NGINX proxy, if the target application is not using the OpenResty distribution then it might need to be replaced with OpenResty distribution. As the filter is written using LUA code, the OpenResty NGINX distribution needed as it can support running LUA code.

If the target application does not have the OpenResty NGINX or it has any other proxy, OpenResty NGINX with the filters can be placed as another proxy in front of the existing proxy and it can be configured to forward the traffic to the specific application proxy. Though it introduces additional hop, it enables capturing API traffic and thereby enables regression testing, service virtualisation etc.

The detailed steps on how to use the OpenResty NGINX are given in the below link

https://github.com/cube-io-corp/meshd-complete/tree/main/interceptors/nginx/openresty

# Java Interceptors

If both envoy filters and NGINX filters are not a feasible option and the target application from which the API Traffic to be captured is a java based application, then java interceptors can be benefits.

Java interceptors are REST framework/library specific and the supported frameworks are Spring, Jersey and CXF for capturing ingress and traffic and for egress traffic REST Template and okhttp REST client libraries are supported.

Java Interceptors are framework specific request/response filter/interceptor implementations that gets added in the request and response filter/interceptor chain to capture the API Traffic and to send it mesh servers.

The framework specific jars can be built from the source available at the location https://github.com/cube-io-corp/meshd-complete/blob/main/interceptors/java

The following maven pom files can be used to generated the java interceptor for CXF, Spring boot and JAXRS based frameworks like jersey

unified_pom_apache_cxf.xml
unified_pom_jaxrs.xml
unified_pom_springboot_resttemplate.xml

In the above pom, spring boot pom builts the resttemplate based rest client interceptors as well. For client frameworks, respective client library specific pom files can be used to built the specific interceptors.

Once the jars are available then it can be added as dependency in the target application from where the API Traffic to be captured. Once based on the type of framework and the type of interceptors ie. ingress/egress, minor framework/library specific changes should be done in the application.

For more specific details on integrating the java interceptors with the target application, refer the following link

https://github.com/cube-io-corp/meshd-complete/blob/main/interceptors/java/README.md

For details about configuring and controlling the java interceptor functionality, refer the following documentation

https://github.com/cube-io-corp/meshd-complete/wiki/Java-Agent-Configuration


￼￼￼￼￼