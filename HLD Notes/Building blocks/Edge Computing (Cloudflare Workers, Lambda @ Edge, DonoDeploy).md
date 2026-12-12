
Design applications for Edge
- Cold starts, state replication with durable objects, Edge databases, Limits of running code close to users

> [!abstract] TL;DR
> Edge computing runs application code in hundreds of PoPs rather than a handful of regions.
> Cloudflare Workers operates in 330+ cities with sub-5 ms cold starts by sharing one V8 process across thousands of tenants
> The appeal is latency: compute within milliseconds of most Internet-connected users
> The trap is assuming that moving code closer to users also moves data closer. It does not.
> Successful edge applications are hybrid: stateless transforms at the edge, system of record at the origin, and carefully chosen stateful primitives (Durable Objects, D1, Turso) bridging the gap.

### Edge Runtime and Cold Starts
- CDN and Edge Delivery introduced the CDN as a Cache layer. Edge computing extends that layer with programmable request handling. Three runtime families dominate
	- V8 isolates
		- share a single V8 process across thousands of tenants on one machine.
		- Context-switching between isolates requires no OS-level process switch.
		- Cold start is approximately 5ms and memory overhead is roughly 3 MB per tenant, compared to 35 MB for a Node.JS Lambda container.
		- The trade-off: code must target JavaScript, TypeScript, or WebAssembly. No native binaries, no arbitrary system calls.
	- WebAssembly sandboxes
		- Compile tenant code to Wasm and spin a fresh Wasmtime sandbox per request
		- This gives the strongest per-request isolation and true polyglot support (Rust, Go via TinyGo, JavaScript via Javy). Cold starts are on the order of microseconds for lightweight functions.
	- MicroVM Platforms
		- (AWS Lambda@Edge, Fly.io via Firecracker) boot a hardware-virtualized VM per tenant. Full OS semantics, any language, but cold starts of 50 to 100 ms and higher memory overhead.

- The CPU budget is the constraint that shapes everything. On the current Workers Standard plan, each HTTP request defaults to 30 seconds of CPU time and can be raised up to 5 minutes; the Workers Free plan caps CPU at 10 ms per request (wall-clock time during `await` does not count toward CPU time).
- The legacy Bundled plan's 50 ms CPU ceiling remains on grandfathered Workers but is no longer the default for new deployments. CloudFront Functions are far tighter: sub-millisecond execution, 2 MB memory, 10 KB code, ECMAScript 5.1 only
- Lambda@Edge allows up to 30 seconds but deploys only to CloudFront's 15 Regional Edge Caches, not to every PoP.

|Platform|Cold start|CPU budget|Memory|Locations|Language|
|---|---|---|---|---|---|
|Cloudflare Workers|~5 ms|30 s default, 5 min max (Paid); 10 ms (Free)|128 MB|330+ cities|JS/TS/Wasm|
|CloudFront Functions|sub-ms|sub-ms|2 MB|750+ PoPs|ES 5.1 only|
|Lambda@Edge|50 to 100 ms|30 s|128 MB (viewer) / 10 GB (origin)|15 Regional Edge Caches|Node/Python|
|Deno Deploy|sub-50 ms|configurable|512 MB|global (multi-region)|TS/JS/Wasm|
|Fastly Compute|microseconds|configurable|128 MB|~90 cities|Rust/Go/JS (Wasm)|
|Vercel Edge Functions|~5 ms|30 s (Fluid)|128 MB|multi-region|JS/TS|

### Stateful edge with Durable Objects
- Most edge runtimes are stateless by design. Durable Objects (DOs) break that rule. A DO is a single-instance, named, locality-bound actor with private SQLite storage.
- Every request for a given name, from anywhere in the world, routes to the same instance on the same machine.
- SQLite runs in the same thread as application code. Queries execute synchronously in microseconds because the database is a library call, not a network hop. The absence of `await` between a SELECT and an UPDATE is the correctness property: no concurrent request can interleave because JavaScript is single-threaded and the "input gate" holds other events during an await.
- Writes are asynchronously replicated to five "durability follower" machines in different datacenters via Cloudflare's Storage Relay Service. The "output gate" holds the Worker's response until at least 3 of 5 followers acknowledge the write. This guarantees durability without blocking application code.
- **WebSocket hibernation** extends DOs for real-time use cases. Using `ctx.acceptWebSocket()` instead of `ws.accept()`, the runtime can evict the DO from memory while keeping TCP connections open at the edge. The DO wakes only when a message arrives.
- A chat room with 10,000 idle connections incurs zero duration charges until someone speaks.

### Edge databases and storage
- Edge databases solve the read path. Writes still bottleneck at a primary, but reads can be served from nearby replicas.
- **D1** is Cloudflare's SQLite-backed edge database. Under the hood, each D1 database is a Durable Object with automatic read replicas in every supported region
- The Sessions API provides read-your-writes consistency: every write returns a monotonic "bookmark" (a Lamport timestamp). Clients pass that bookmark on subsequent reads, and replicas wait until they have replayed up to that point before answering.
- Confirm lag from ENAM primary to WEUR replica is approximately 55 ms.
- WorkersKV
	- Eventually consistent global KV store
	- Reads from a cached POP are served with low latency. Writes propogates asynchronously
	- Designed for mostly read, occasional write pattern like feature flags and configuration
	- It is not transactional and no compare-and-swap
- R2
	- S3-compitable object storage with zero egress fees
- Hyperdrive
	- Connection pool and query cache for external PostgreSQL/MySQL databases
	- It routes queries over Cloudflare's backbone, reducing connection overhead and caching read results at the edge. It does not make a regional Postgres global; it makes accessing one faster from the edge.
- Turso
	- uses libSQL (a SQLite fork) with "embedded replicas" that maintain a local SQLite file synced from a cloud primary
	- Reads are zero-latency (local file); writes go to the primary. This is the closest thing to a true edge-first database today

### Patterns that works at the edge
- Edge cache with stale-while-revalidate
	- Serve stale content instantly while refreshing in the background
	- Combined with tiered cache
- Edge API gateway
	- Auth token validate, rate limiting, request routing, and header manipulation all fit comfortably within a handful of milliseconds of CPU time, well under the Standard 30-second default. The edge becomes a security and routing front door without adding origin latency.
- Edge SSR and React Server Components
- Smart routing
- Edge ML inference

### When not to use edge
- Heavy compute
- Chatty origin calls
- Synchronous fan-out
- Strong consistency across regions

### Trade-offs

|Approach|Pros|Cons|Best when|Our Pick|
|---|---|---|---|---|
|Full origin (single region)|Simple, one data model|100 to 200 ms for far users|Internal tools, regional apps|Only for internal/regional|
|CDN cache at edge|Huge latency win on cached paths|Stale data, no dynamic logic|Static + occasionally-dynamic|Default for static assets|
|Edge compute (stateless)|Personalized rendering, A/B, auth at 5 ms cold start|CPU budget (30 s default on Paid, 10 ms on Free), no state|Redirects, auth, transforms|Default for request shaping|
|Edge compute + Durable Objects|Stateful near users, 3-of-5 durability|Single-instance bottleneck, pinned to one region|Session state, rate limiting, coordination|When you need per-key state|
|Edge database (D1/Turso replicas)|Low-latency reads, session-pinned consistency|Writes still centralized, bookmark plumbing|Read-heavy, eventual OK for most reads|When reads dominate 10:1|
|Edge-first local database (CRDT)|True offline, zero-latency reads|Restricted data model, sync complexity|Collaborative apps, field workers|Niche but powerful|
Common pitfalls
- Using KV as a transactional store
- Thundering herd at origin on cache miss
- Pinning Durable Objects in one region for a global audience
- Running heavy compute past the configured CPU limit
- Chatty origin calls amplifying edge latency

Key takeaways

- Edge shines when latency matters and the work is small. It fails when you treat it as a cheaper origin.
- V8 isolates eliminated cold starts as a blocker (~5 ms vs 50 to 100 ms for Lambda@Edge), but the per-request CPU budget (10 ms on Free, 30 s default up to 5 min max on Paid) still shapes what you can do per request.
- Durable Objects are single-instance actors with embedded SQLite. The single-writer property eliminates distributed coordination for per-key state.
- D1's Sessions API provides read-your-writes consistency via monotonic bookmarks. Without it, reads fall back to eventual consistency with no guarantees.
- R2's zero-egress pricing makes edge-served static assets dramatically cheaper than S3 at scale.
- The edge is additive to a regional origin, not a replacement. Most successful edge apps are hybrid: stateless transforms at edge, system of record at origin.
- Pick a consistency story explicitly: read-your-writes (D1 Sessions), eventual (KV), or strong single-writer (Durable Objects). Silence here creates bugs.