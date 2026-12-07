
Rate limiting caps how often a principal (user, API key, IP, tenant) can call an API within a time window and rejects the excess with HTTP 429

Token bucket is the default algorithm. it allows bursts up to configured capacity and refills at a steady rate.
Centralized Redis with Lua scripting for atomicity at moderate scale
Adaptive concurrency limits

Why rate limit
- Rate limiting defends against three classes of failure that a backend cannot otherwise distinguish
	- Malicious abuse
	- Accidental abuse
	- Cost runaway
- Monetization
- SLO protection

Algorithms
- Fixed window
- Sliding window log
- Sliding window counter
- Token bucket
- Leaky bucket
- GCRA (Generic Cell Rate Algorithm)

Distributed rate limiting
- A single process counter is trivial. The hard problem is making the counter consistent across a fleet of servers that all see parts of the same user's traffic.
- Central Redis with Lua
	- A simplest correct design. A Lua script runs automatically inside Redis (single-threaded execution), collapsing read-modify-write into one round trip.
- Dedicated rate-limit service
- Cell-based local counters

Where to enforce
- Client to
	- Edge / CDN IP + ASN limits Cloudflare 81M +req/s
	- API Gateway - Token bucket per API key Redis Lua
	- Service - Adaptive concurrency Envoy filter
	- Database Per-role connection limit `statement_timeout`

Trade-offs

|Algorithm|Accuracy|Memory/Key|Burst Tolerance|Best When|Our Pick|
|---|---|---|---|---|---|
|Token bucket|High|2 values|Excellent (capacity C)|General-purpose API limits|**Default choice**|
|Sliding window counter|~94% (6% gap)|2 integers|Good (weighted)|High-scale edge (Cloudflare)|When central Redis is infeasible|
|GCRA|Exact (rolling)|1 scalar|Configurable (tau)|Precise smoothing, minimal state|When you need rolling-window exactness|
|Fixed window|Exact within window|1 integer|Poor (2x at boundary)|Coarse, non-critical counters|Daily-quota counters where 2x boundary burst is acceptable|
|Sliding window log|Exact|O(limit)|Exact|Security-critical low-volume endpoints|Login, payment auth only|

Enforcement points

|Enforcement Point|Context|Latency Added|Blast Radius|Our Pick|
|---|---|---|---|---|
|Edge (CDN/WAF)|IP, ASN, headers|~0 ms (inline)|Best (rejects before infra)|Coarse abuse limits|
|API Gateway|Auth token, tier, endpoint|0.1 to 0.5 ms (Redis)|Good|Precise per-user limits|
|Service (sidecar)|Full request context, latency|Sub-ms (local)|Per-instance only|Adaptive concurrency|
|Database|Connection, query cost|N/A (last line)|Narrowest|Connection pool guard|

Common pitfalls
- 