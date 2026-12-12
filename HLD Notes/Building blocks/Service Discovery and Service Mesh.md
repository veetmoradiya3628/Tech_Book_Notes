
## Finding and talking to services

Service discovery answers "where is service B right now ?" for every inter-service call
Solution range from DNS with short TTLs, to registries like Consul and Kubernetes Services, to mesh based sidecars that resolve endpoints locally.
A service mesh extends discovery by inserting a proxy (Envoy, Linkerd2-proxy) next to every pod, giving you mTLS, retries, circuit breaking, and distributed tracing without changing application code. The cost is real Istio sidecars consume ~0.20 vCPU and 60 MB RAM per pod at 1000 RPS. Do not adopt a mesh until you have 20+ services and a clear need for the full bundle.

## Service discovery models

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

## Kubernetes Service Model

- ClusterIP service gets a virtual IP; kube-proxy on every node programs iptables (or nftables, the recommended successor since K8s 1.33) rules that DNAT traffic toward one of the backend pods.

## Service Mesh - data plane vs. control plane

- The data plane is responsible for conditionally translating, forwarding, and observing every network packet... the control plane takes a set of isolated stateless sidecar proxies and turns them into a distributed system

## What meshes provide

- mTLS
- Retries with budgets
- Circuit breakers and outlier detection
- Distributed tracing
- Traffic splitting
- Per-service authorization policies

## Major mashes

- Istio
- LinkerD
- Cilium
- Consul connect

## Trade-offs

| Approach                                    | Pros                                                      | Cons                                          | Best when                                         | Our Pick |
| ------------------------------------------- | --------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------- |
| DNS-only discovery                          | Zero infra; universal                                     | No health checks; TTL caching breaks failover | Small/static topologies                           | Small static fleets (< 10 nodes) with tolerance for minute-scale failover |
| Consul / etcd registry                      | Strong consistency; active health; metadata               | You operate it; Raft quorum ops               | Medium estates, non-k8s, mixed VM/container       | **Mixed estates** |
| Kubernetes Services + EndpointSlices        | Built-in; scales to 100K+ endpoints                       | Limited advanced L7 routing                   | Most k8s workloads                                | **Default for k8s** |
| Client-side (gRPC xDS, Finagle)             | No extra hop; latency-aware LB                            | Every language needs a client                 | Internal RPC, you control all callers             | When single-language |
| Service mesh (Istio sidecar)                | mTLS + retries + tracing + policy; language-agnostic      | 60 MB + 0.20 vCPU per pod; complex upgrades   | Many services, compliance mandate, multi-language | **20+ services, multi-lang** |
| Ambient / eBPF mesh (Istio ambient, Cilium) | 3x CPU / 5x memory savings vs sidecar for L4; simpler ops | Newer; fewer L7 features; kernel dependency   | Large k8s estates with cost pressure              | **Direction of travel** |

## Common pitfalls

- Adopting mesh before you need one
- Debugging across sidecars
- Certificate rotation failures
- Retry storms without budgets
- mTLS without authorization

## Key takeaways

- Service discovery is mandatory; a service mesh is a deliberate choice. Many teams buy mesh features they never use.
- If you only need mTLS, cert-manager and NetworkPolicies cost far less than a full mesh.
- Envoy is the de facto data plane; Linkerd is lighter and faster (26 MB, 6 ms median overhead), Istio is feature-rich but heavier (60 MB, 17 ms median overhead).
- The control plane never sits on the request path. If it goes down, existing proxies keep routing with stale config, but new deployments stop working.
- Sidecars buy language-agnostic policy at the cost of 1-5% CPU and 30-200 MB RAM per pod. Ambient mode and eBPF cut this by roughly 3x CPU and 5x memory for L4-only workloads.
- Do not adopt a mesh until you have 20+ services and clear needs for the full bundle (mTLS + retries + tracing + policy + traffic splitting).
- The direction of travel is sidecar-less: Istio ambient, Cilium eBPF, and proxyless gRPC. Evaluate before committing to per-pod sidecars.
