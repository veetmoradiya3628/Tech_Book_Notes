
- Decoupling at scale
- Queues vs. logs
- Kafka vs. RabbitMQ vs. SQS 
- delivery semantics
- partitioning
- consumer groups

Queue vs. Stream
- A queue - SQS, a RabbitMQ classis or quoram queue tracks per-message state. visible, in-flight, acknowledged.
- Once acknowledged the message is gone
- If you add new consumer service next month, it starts from "now" with no history

- A log - kafka, kinesis, Pulsar, RabbitMQ streams stores durable, offset addressable segments.
- Each consumer group tracks its own offset
- Adding a new consumer group replays history from offset 0 without distributing existing consumers.
- The log is not just a transport mechanism, it is the source of truth that downstream systems (search indexes, caches, warehouses, microservices) derive their state from

Use a log when you need replay, multi-subscriber fan-out, or CDC. Use a queue when you need simple work distribution with per-message acks and no history

Delivery guarantees

At-most-once
- The producer sends and moves on. Messages can be lost on broker restarts (Kafka acks=0)

At-least-once
- The producer retries until it gets an ack, and the consumer may see the same record twice. be precise about where the duplicate comes from. 

Exactly-once
- **Exactly-once semantics** is a distributed system guarantee where each logical message or operation produces a single, committed effect on the final state, even if network failures, retries, or broker crashes cause the message to be delivered or processed multiple times internally.

Kafka architecture
- Topics
	- A Kafka topic is split into N partitions
- Partitions
	- Each partition is a replicated log with one leader and several followers.
- ISR
	- The **ISR** (in-sync replicas) is the subset of replicas that have caught up to the leader.
- KRaft

- `acks=all` + `min.insync.replicas=2` on replication factor 3 guarantees no data loss under single-broker failure
- Adding partitions is not a free scale-out. Kafka's docs are explicit adding partitions doesn't change the partitioning of existing data.
- KRaft replaced Zookeeper with an internal Raft-based metadata quoram
- Tiered storage offloads older log segments to object storage significantly reducing storage cost for long-retention topics while keeping recent data on local disks for hot reads

RabbitMQ and AMQP - exchanges, flexibility, routing
- RabbitMQ implements AMQP 0-9-1. Producers publish to an exchange, bindings attach queues to exchanges with a routing key pattern
	- Direct Exchange
	- Fanout Exchange
	- Topic Exchange

RabbitMQ also added support for streams

Use RabbitMQ when you need rich routing (topic/fanout/headers), low-latency task distribution, or RPC-style request/reply patterns. Use Kafka when you need a durable, replayable event log.

| System       | Model | Throughput                                | Ordering           | Ops burden                 | Best for                     |
| ------------ | ----- | ----------------------------------------- | ------------------ | -------------------------- | ---------------------------- |
| SQS Standard | Queue | Unlimited                                 | None               | Zero (managed)             | Async jobs in AWS            |
| SQS FIFO     | Queue | 300 TPS (3K batched, 70K high-throughput) | Per MessageGroupId | Zero                       | Ordered work in AWS          |
| Kinesis      | Log   | 1 MB/s or 1K records/s per shard          | Per shard          | Low (managed)              | AWS-native streaming         |
| Pulsar       | Log   | High (BookKeeper)                         | Per partition      | Medium (brokers + bookies) | Multi-tenant, geo-replicated |
| Redpanda     | Log   | Kafka-compatible, C++, no JVM             | Per partition      | Low (single binary)        | Low-latency, edge            |

Consumer patterns
- Consumer groups
	- **Consumer groups** distribute partitions across members, and one partition goes to exactly one member.
	- A _consumer group_ therefore cannot have more active consumers than partitions, which is the classic ceiling on parallelism.
	- Now there can be with share groups with recent changes of kafka
- Backpressure
	- **Backpressure** is a flow control mechanism where a slow downstream consumer signals upstream producers to reduce their data emission rate, preventing system collapse from unbounded memory growth or data loss.
	- Bounded buffer
- Dead letter queue (DLQ)
	- after N retries with exponential backoff, produce the failing record to a `<topic>.DLQ`, commit the offset, and move on. This is the Dead Letter Channel pattern from Hohpe and Woolf's _Enterprise Integration Patterns_
- Lag monitoring
	- The difference between log-end offset and committed offset.

The producer retry creates a duplicate at the broker; the idempotent producer dedupes by PID+sequence, and the consumer deduplicates using a persisted idempotency key before committing the offset.

Trade-offs

| System       | Throughput               | Ordering           | Replay                 | Ops burden                      | Cost model      | Our Pick                              |
| ------------ | ------------------------ | ------------------ | ---------------------- | ------------------------------- | --------------- | ------------------------------------- |
| Kafka        | 10-50 MB/s per partition | Per partition      | Full log replay        | High (JVM, KRaft, disks)        | Infra + team    | Ordered event streams, CDC, analytics |
| SQS Standard | Unlimited                | None               | No                     | Zero                            | Pay-per-request | Async jobs in AWS, no ordering needed |
| SQS FIFO     | Up to 70K TPS            | Per MessageGroupId | No                     | Zero                            | Pay-per-request | Ordered work queues in AWS            |
| RabbitMQ     | Tens of K/s per queue    | Per queue          | Queues no; streams yes | Medium (Erlang, quorum queues)  | Infra           | Rich routing, RPC, task distribution  |
| Pulsar       | High (BookKeeper)        | Per partition      | Full replay            | Medium-High (brokers + bookies) | Infra           | Multi-tenant SaaS, geo-replication    |
| Kinesis      | 1 MB/s per shard         | Per shard          | Up to 365-day replay   | Low (managed)                   | Per-shard-hour  | AWS-native streaming, small teams     |

Decision Rule
- Use kafka for partitioned ordered streams with replay.
- Use SQS when you do not need ordering or replay and want zero ops
- Use RabbitMQ when you need flexible routing patterns
- Use Kinesis or Pulsar when your constraints (AWS-native or multi-tenant) demand them

Common pitfalls
- Hot partitions
- Stop-the-world rebalance
- Poison messages without a DLQ
- Unbounded retention without backpressure
- Using kafka for RPC style request/response
- Ignoring consumer lag until retention expires

Key take aways

- A queue delivers each message to one consumer and deletes it. A log is an append-only, replayable record that many consumer groups read independently. These are models, not products: RabbitMQ ships both.
- At-least-once with idempotent consumers is the honest, practical delivery guarantee. Kafka's exactly-once holds for reading, processing and writing on Kafka topics; other destinations need cooperation (offset stored with the output) rather than being impossible.
- The partition is the unit of parallelism and the boundary of ordering. A consumer _group_ cannot have more active consumers than partitions; a share group (KIP-932, production-ready in Kafka 4.2) can, at the cost of per-partition ordering.
- Ordering is only meaningful per partition. Design your partition key for the ordering you need (typically entity ID).
- Partition count is nearly permanent. Increasing it later reshuffles `hash(key) % N`, and Kafka "will not attempt to automatically redistribute data in any way," so a key's history and its future live on different partitions and per-key ordering breaks across the change. Over-provision at creation.
- DLQs are not optional. Poison messages will happen, and without a DLQ they block the entire partition indefinitely.
- Use Kafka for ordered event streams with replay. Use SQS for zero-ops async jobs. Use RabbitMQ for rich routing and task distribution.