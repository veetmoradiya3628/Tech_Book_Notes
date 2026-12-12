
- Long polling
- Server-Sent Events
- Websockets
- WebRTC
- MQTT

- Long polling works through any proxy but wastes headers per message.
- SSE gives you one-way server push with automatic reconnect for free
- WebSockets give full-duplex at 2 to 14 bytes of framing overhead per message
- WebRTC gives low tens-of-milliseconds peer-to-peer media but demands STUN/TURN infrastructure
- MQTT gives IoT devices delivery guarantees at 2 bytes of overhead.

## The problem with HTTP Request response model

- HTTP is half-duplex by design
- Redundant API calls to server is a overhead

## Long polling

- Long polling is the simplest server-push hack. The client sends a GET request. The server holds it open (parking the coroutine or thread) until data arrives or a timeout hits (typically 30 to 60 seconds). The server responds, and the client immediately reconnects

## SSE

- SSE is a one-way, server-to-client streaming protocol defined by the WHATWG HTML Living Standard. The client opens a standard HTTP GET; the server responds with `Content-Type: text/event-stream` and keeps the connection open, sending `data:` lines as events arrive.
- Automatic reconnect with resume it supports
- Use SSE for live dashboards, price tickers, notification feeds, and log tails where the client only reads.

## Websockets - RFC6455

- Websockets are the full-duplex answer
- The client sends an HTTP/1.1 Upgrade: websocket with a random Sec-WebSocket-Key, The server responds with 101 switching protocols and a Sec-WebSocket-Accept value.
- After the handshake, the TCP connection switches to a binary framing protocol

## WebRTC

- for peer-to-peer media
- WebRTC is a browser-native specification for media capture, codecs, NAT traversal, and peer-to-peer transport.
- It does not define signaling. Peers exchange SDP offers and ICE candidates over a channel you supply (typically a WebSocket to your server)
- ICE tries three paths in order: direct UDP (host candidates), STUN (server tells the client its public IP), and TURN (relay through a server) if NAT punching fails. Media rides SRTP; DataChannels ride SCTP over DTLS over UDP.
- At scale, peer-to-peer meshes become impractical beyond roughly 4 to 6 participants because each peer sends N-1 streams (total bandwidth scales as N*(N-1)).
- Production systems use a Selective Forwarding Unit (SFU) that receives each sender's stream once and forwards per-subscriber without transcoding.
- Use WebRTC for voice/video calls, gaming, and low-latency data sync. Budget for TURN bandwidth: an estimated 10 to 20% of calls may require relay on networks with restrictive NATs.

## MQTT for IoT

- MQTT is a publish/subscribe wire protocol (OASIS standard) designed for constrained devices with as little as 2 bytes of overhead per message.
- Clients connect to a central broker over TCP (or WebSocket). Three QoS levels control delivery.
    - QoS 0 - fire-and-forget
    - QoS 1 - at-least-once
    - QoS 2 - exactly once via a four-packet handshake
- QoS 2 is academically interesting but rarely used in practice. Most IoT deployments use QoS 1 with application-level deduplication because the four-round-trip cost of QoS 2 is prohibitive for high-frequency telemetry
- Use MQTT for IoT telemetry, fleet tracking, and industrial sensors where battery life and bandwidth matter more than latency.

## Scaling real-time connections

- A persistent connection pins a user to a specific process. You cannot round-robin the next message to any server.
    - Sticky routing
        - The load balancer hashes on user_id (or a signed resume token) so reconnects land on the same gateway. L7 load balancers (Envoy, Nginx) must be WebSocket-aware to avoid closing idle connections
    - A pub/sub backplane
        -  When user A sends a message to user B, and they are on different gateways, the backplane (Redis Pub/Sub, NATS, Kafka) routes the event to B's gateway. Every gateway subscribes to channels relevant to its connected users
    - Kernel tuning
        - Each WebSocket is one file descriptor plus TCP send/receive buffers. With default Linux TCP buffer maximums (~128 KB receive, ~64 KB send), 100,000 connections can consume tens of gigabytes of kernel memory. Production systems shrink `tcp_rmem` and `tcp_wmem` to 4-16 KB for mostly-idle sockets, raise `fs.file-max` to 12M+, and set `ulimit -n` to 20M

## Trade offs

| Approach     | Direction               | Overhead                      | Reconnect                      | Best when                                 | Our Pick |
| ------------ | ----------------------- | ----------------------------- | ------------------------------ | ----------------------------------------- | ----------------------------------- |
| Long polling | Bidirectional (awkward) | Full HTTP headers per message | Client re-GETs immediately     | Fallback for blocked WS; legacy proxies   | Fallback only |
| SSE          | Server to client        | HTTP stream, auto-reconnect   | Built-in Last-Event-ID         | Dashboards, tickers, notifications        | Server-push-only use cases |
| WebSocket    | Full-duplex             | 2-14 bytes per frame          | Manual (resume token + replay) | Chat, multiplayer, collab editing         | Default for bidirectional real-time |
| WebRTC       | Peer-to-peer            | UDP, SRTP                     | ICE restart                    | Voice/video, gaming, P2P data             | Media and ultra-low-latency data |
| MQTT         | Pub/sub (broker)        | 2 bytes minimum               | Persistent sessions (QoS 1/2)  | IoT, constrained devices, fleet telemetry | IoT with delivery guarantees |

## Rule

- Start with SSE if you only need server-to-client. Move to WebSockets the moment you need bidirectional communication or binary framing. Use WebRTC only for media or when you need sub-50 ms P2P latency. Use MQTT for IoT devices where battery and bandwidth are primary constraints.

## Common pitfalls

- Load balancer idle timeouts kill WebSockets
- Thundering herd on reconnect
- Per-connection memory exhaustion
- Sticky sessions break on mobile IP changes
- Backpressure on slow consumers
- Browser 6-connection limit with SSE on HTTP/1.1

## Key takeaways

- WebSockets are the default for bidirectional real-time. SSE is underrated for server-to-client-only use cases and requires zero client libraries.
- The WebSocket handshake is a standard HTTP Upgrade; after 101, framing overhead drops to 2-14 bytes per message.
- Persistent-connection services scale on per-gateway resources (file descriptors, TCP buffers, heap), not request throughput. Tune the kernel.
- Sticky routing plus a pub/sub backplane is the canonical horizontal scaling pattern for WebSocket fleets.
- Design reconnect into the protocol from day one: sequence numbers, server-side message buffers, and exponential backoff with jitter.
- HTTP/2 Server Push is dead (Chrome 106, 2022). Do not confuse it with server-to-client streaming.
- WebRTC is not a WebSocket replacement. It is a peer-to-peer media layer with a WebSocket signaling channel underneath.
