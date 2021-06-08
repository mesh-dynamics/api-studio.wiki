Following are feature limitations in web version:
* **CORS**: Web version can call only same origin API requests or CORS allowed domains
* **GRPC**: gRPC calls need HTTP2 calls explicitly, hence needs Devtool
* **Mock server**: Mock server requests are handled by inbuilt proxy in devtool