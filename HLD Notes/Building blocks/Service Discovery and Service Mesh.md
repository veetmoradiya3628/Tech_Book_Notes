
Finding and talking to services

Service discovery answers "where is service B right now ?" for every inter-service call
Solution range from DNS with short TTLs, to registries like Consul and Kubernetes Services, to mesh based sidecars that resolve endpoints locally. 
A service mesh extends discovery by inserting a proxy (Envoy, Linkerd2-proxy) next to every pod, giving you mTLS, retries, circuit breaking, and distributed tracing without changing application code. The cost is real Istio sidecars consume ~0.20 vCPU and 60 MB RAM per pod at 1000 RPS. Do not adopt a mesh until you have 20+ services and a clear need for the full bundle. 

Service discovery models
- Client side discovery
	- The caller queries a registry (Eureka, Consul, Zookeeper) and picks an instance itself.
	- Adv. is no extra network hop
	- Dis. Adv is that every language needs a mature client library.
- Server-side discovery
	- The caller hits a stable VIP or load balancer that knows the backends.
	- AWS ALB with target groups and kubernetes ClusterIP Services are canonical examples
	- Clients stay dumb. The cost is a proxy hop and a shared failure domain at the LB.
- Mesh-based discovery
	- The caller sends to localhost; a sidecar proxy resolves the target using config streamed from a control plane. This is client-side discovery with a local-proxy: The application stays trivial, but you pay the sidecar's CPU and memory overhead.


