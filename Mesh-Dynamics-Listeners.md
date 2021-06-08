# What are Mesh Dynamics Listeners?

Mesh Dynamics Listeners are programs that can be integrated with the application under test to capture the API traffic at each service in Micro-services based application or Monoliths.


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




