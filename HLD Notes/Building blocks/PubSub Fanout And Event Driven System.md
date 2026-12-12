
Pub/Sub which means Publish/Subscribe is the 1:N messaging pattern a publisher sends to a topic, and the broker copies the message to every subscription. It is the broadcast cousin of the queue which is 1:1.

Radis Pub/Sub is the radio which is fire-and-forget, instant and no memory. Kafka is news paper with an archive room - every edition is numbered and shelved, and a new subscriber can start reading from edition #1.

## Pub/Sub pattern

- A publisher that emits message
- A topic (the named channel)
- A subscription (an interest expression)
- and a subscriber that receives copies of matching messages.
- Each subscription gets its own copy of every matching message. this is the fundamental difference with queue where a queue delivers each message to exactly once competing consumer, a pub/sub delivers each message to every subscriber
- Subscription can be durable or ephemeral and content-based filter predicates on message attributes

| System               | Durability         | Ordering                            | Delivery                             | Throughput                                                  | Best for |
| -------------------- | ------------------ | ----------------------------------- | ------------------------------------ | ----------------------------------------------------------- | ---------------------------- |
| Redis Pub/Sub        | None               | Per-connection                      | At-most-once                         | High (single-threaded bound)                                | Cache invalidation, presence |
| NATS Core            | None               | Per-publisher                       | At-most-once                         | Sub-ms                                                      | Microservice events, IoT |
| Redis Streams        | Retention-based    | Per-stream                          | At-least-once                        | High                                                        | Lightweight durable pub/sub |
| NATS JetStream       | Replicated         | Per-stream                          | At-least-once / exactly-once         | ~10ms                                                       | Cloud-native messaging |
| Kafka                | Retention-based    | Per-partition                       | At-least-once (EOS available)        | Typically 10s of MB/s per partition                         | Analytics + app eventing |
| Google Cloud Pub/Sub | 7 days (unacked)   | Per-ordering-key                    | At-least-once (exactly-once on pull) | 500M+ msg/sec internal                                      | Cross-service cloud events |
| SNS + SQS            | SQS: up to 14 days | SNS Standard: none; FIFO: per-group | At-least-once                        | SNS FIFO: 300 msg/s per group; 3K msg/s per topic (default) | AWS-native fan-out |
| MQTT                 | Broker-dependent   | Per-publisher (QoS 1/2)             | QoS 0/1/2                            | Varies                                                      | IoT, constrained devices |

## Delivery semantics

- At-most-once
    - Redis Pub/Sub, NATS Core
    - the broker writes to the subscriber's socket and forgets. if the subscriber is disconnected or slow, the message is lost. No retry, no ack, no persistence.
- At-least-once
    - Google Pub/Sub, SNS + SQS, Kafka default
    - The broker retries until the subscriber acknowledges.
    - Duplicates are possible on publisher retry, broker crash mid-ack, or consumer crash after side-effect but before commit
- Exactly-once
    - Kafka EOS, Google Pub/Sub pull only, MQTT QoS2
    - Only holds within one system boundary.
    - The moment you make an external RPC or write to a database, the chain breaks.

The consumer is responsible for idempotency and not broker.

## Fan-out strategies

- When a producer has N followers, how do you make sure all N see the event ? This is the fan-out problem, and it has three solutions
    - Fan-out on write (push)
        - At publish time insert the message into each follower's inbox
    - Fan-out on read (pull)
        - Do no work at publish time. At read time query each followed author's timeline and merge.
    - Hybrid
        - Push for normal users. pull for celebrities.

## Push vs. Pull latency

- Push (broker initiates)
    - lowest delivery latency, no polling overhead. Google Pub/Sub push subscriptions POST each message to an HTTPS endpoint. AWS SNS is push-only to subscribers (HTTP, SQS, Lambda). MQTT is push from broker to subscriber
- Pull (Subscriber polls)
    - subscriber controls rate, large batch sizes give high throughput. Kafka consumer groups are pull-only by design. Google Pub/Sub recommends pull for "GBs per second" workloads

The trade-off: push is simpler for consumers ("my code runs when an event happens") but requires flow-control protocols to handle slow subscribers. Pull adds client-side complexity (cursor management, ack-deadline extension, rebalance handling) but decouples consumer slowness from broker health.
Use push when latency matters and subscribers are fast. Use pull when throughput matters and subscribers process at varying speeds.

## Durability spectrum

- Redis Pub/Sub has zero durability
- SNS + SQS is AWS pattern
- Google Cloud Pub/Sub

## Trade offs

| Approach                | Durability      | Ordering                        | Latency    | Ops Cost            | Our Pick                              |
| ----------------------- | --------------- | ------------------------------- | ---------- | ------------------- | ------------------------------------- |
| Redis Pub/Sub           | None            | Per-connection                  | Sub-ms     | Low                 | Cache invalidation, typing indicators |
| Kafka (consumer groups) | Retention-based | Per-partition                   | Tens of ms | High (JVM, disks)   | Ordered event streams with replay     |
| SNS + SQS               | SQS: 14 days    | Standard: none; FIFO: per-group | Tens of ms | Zero (managed)      | AWS-native durable fan-out            |
| Google Cloud Pub/Sub    | 7 days          | Per-ordering-key                | Tens of ms | Zero (managed)      | GCP-native cross-service events       |
| NATS JetStream          | Replicated      | Per-stream                      | ~10ms      | Low (single binary) | Lightweight durable messaging         |

## Decision rule

- Use Redis Pub/Sub for ephemeral notifications where loss is tolerable. Use Kafka when you need replay, per-key ordering, and multiple independent consumer groups. Use SNS+SQS when you are on AWS and want durable fan-out without running infrastructure. Use Google Pub/Sub on GCP. Use NATS JetStream when you want Kafka semantics without Kafka ops.

## Common pitfalls

- Silent message drops in Redis Pub/Sub
- Unbounded fan-out *The celebrity problem*
- Missing ordering guarantees
- Zombie subscribers causing backpressure
- At-least-once duplicates without idempotent consumers
- One topic, one purpose

## Key takeaways

- Pub/sub is fan-out: every subscriber gets every matching message. It is not a load-balancer.
- Redis Pub/Sub is ephemeral and will silently drop messages. Use Streams, Kafka, or SNS+SQS when delivery matters.
- Fan-out on write is fast to read but breaks on celebrities. Hybrid (push for normal, pull for celebrities) is required at social-network scale.
- Global ordering does not scale. Design for per-key ordering (user_id, order_id) and accept that cross-key events are unordered.
- Push is simpler for consumers; pull is simpler for the broker. Choose based on where you want to absorb slow consumers.
- SNS+SQS is the simplest durable fan-out on AWS and solves most problems without running infrastructure.
- At-least-once with idempotent consumers is the honest delivery guarantee. "Exactly-once" only holds within one system boundary.
