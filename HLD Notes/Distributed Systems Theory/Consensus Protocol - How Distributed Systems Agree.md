> [!abstract] TL;DR
> - Consensus is how a group of nodes agree on one value despite crashes and network delays.
> - Practical protocols (Raft, Multi-Paxos) are always safe but only guarantee liveness when the network is well-behaved enough for a leader to hold its role.
> - Every committed decision costs at least one round trip to a majority, so use consensus sparingly: for the state that must be correct (leader identity, cluster membership, transaction metadata), not for every request.
> - A cluster of 2N+1 nodes tolerates N failures. etcd runs 3 to 5 nodes with a 100 ms heartbeat and < 10 ms WAL fsync p99. If you are reaching for consensus per request, you probably do not need strong consistency at that layer.

#### What consensus solves ?
- how do N processes agree on a single value when some may crash and messages may be lost or delayed ?
- Consensus protocol must satisfy three properties
	- **Agreement** - All correct processes decide the same value
	- **Validity** - The decided value was proposed by some process
	- **Termination** - Every correct process eventually decides
- You cannot distinguish a crashed peer from a slow one, so any algorithm must either wait forever (losing termination) or proceed with partial information (risking disagreement)
- The dominant use of consensus is the **replicated state machine** (RSM): a group of nodes agrees on an ordered log of commands, each applies those commands deterministically, and the group behaves as a single fault-tolerant machine. Leader election, distributed locks, configuration stores (etcd, ZooKeeper), and strongly-consistent databases (CockroachDB, Spanner) are all RSMs under the hood.

#### Paxos
- It's majority-quorum consensus protocol. It has three roles: proposer, acceptor, and learner
- A single-decree Paxos run chooses one value in two phases
	- Prepare / Promise
		- A proposer picks a ballot number n and asks a majority of acceptors: "Promise not to accept anything numbered lower than n, and tell me the highest value you have already accepted." If a majority promises, the proposer proceeds.
	- Accept / Accepted
		- The proposer sends accept(n, v) where v is either its own value or the highest previously-accepted value reported in phase 1. Once a majority of acceptors accept, the value is chosen.
- A single run takes two round trips. **Multi-Paxos** amortizes this by electing a stable leader that skips phase 1 for subsequent log slots, leaving one round trip per command in steady state.
- **EPaxos** (Moraru et al., SOSP 2013) removes the single-leader bottleneck: any replica can propose, and non-conflicting commands commit in one round trip.

#### Raft
- Raft (Ongaro and Ousterhout, 2014) is equivalent to Multi-Paxos in safety and performance. It won adoption by being understandable, not by being fundamentally different.
- **Leader election.** Every node is in one of three states: follower, candidate, or leader. A follower that does not hear a heartbeat within a randomized election timeout (chosen from [T, 2T -1], where T is the base timeout) becomes a candidate, increments its term, and solicits votes. The randomization prevents simultaneous elections. A candidate wins when it receives votes from a majority.
- The **election restriction** guarantees safety: vote granters require the candidate's log to be at least as up-to-date as their own (comparing last log term, then last log index). This ensures the new leader carries every committed entry.
- **Log replication.** The leader appends client commands to its log, sends AppendEntries RPCs to followers, and commits an entry once a majority have persisted it. Raft's log-matching invariant (same index and term implies same content and identical prefix) is preserved by the leader's single-writer discipline and by followers overwriting conflicting suffixes.
- Membership changes will be taken care by joint consensus
- Log Compaction
- Leader Leases and ReadIndex

#### Byzantine consensus
- Everything above assumes crash-fault tolerance: nodes either follow the protocol or stop. **Byzantine** consensus tolerates nodes that behave arbitrarily, including maliciously. The cost: you need at least 3f+1 replicas to tolerate f Byzantine faults.
- **PBFT** (Castro and Liskov, 1999) uses three phases (pre-prepare, prepare, commit) with O(n^2) messages per decision
- **HotStuff** (Yin et al., 2019) replaces the all-to-all phases with a pipelined three-phase vote aggregated by the leader, achieving O(n) communication per decision and O(n) view change. HotStuff underpins Diem/Libra and most production blockchain consensus.
- **Tendermint** (CometBFT) is a partially-synchronous BFT protocol with rotating leaders used by Cosmos, reaching consensus one block at a time with instant finality.

#### Trade offs

|Approach|Pros|Cons|Best when|Our Pick|
|---|---|---|---|---|
|Raft|Understandable; mature libraries (etcd/raft, hashicorp/raft); clean election + replication + safety decomposition|Single leader per group is a throughput bottleneck; multi-raft layering needed for scale|Most new systems needing strongly-consistent replication|**Default choice**|
|Multi-Paxos|Flexible composition (Flexible Paxos, EPaxos); decades of research variants|Hard to implement correctly; underspecified in the literature|Teams with existing Paxos expertise, Google-class ecosystems|Use if you have 20 years of Paxos tooling|
|ZAB (ZooKeeper)|Battle-tested; totally ordered broadcast; rich client ecosystem|Tied to ZooKeeper; Kafka removed it in 4.0 (KRaft) and other projects are migrating|Existing ZooKeeper deployments during migration|Keep for live ZooKeeper clusters; pick Raft for new builds|
|PBFT / HotStuff|Tolerates malicious nodes; HotStuff is O(n) per decision|Needs 3f+1 replicas; crypto overhead; protocol complexity|Cross-trust-boundary systems: blockchains, permissioned ledgers|Only when you cannot trust participants|
|No consensus (eventual)|Higher availability, lower latency, no quorum|No linearizability; application must handle conflicts|When eventual consistency is acceptable (caches, counters, feeds)|When you do not need agreement|

#### Common pitfalls
- Split leadership without fencing tokens.
- Slow fsync killing commit latency
- Distributed locks without fencing
- Disruptive partitioned follower
- Minority partition accepting writes via stale leader
- Using Raft/Paxos in Byzantine environment

#### Key Takeaways

- Consensus gives you one property: agreement despite crash failures in a minority of nodes. That is expensive (one RTT per commit to a majority), so use it sparingly.
- FLP impossibility means no protocol can guarantee both safety and liveness in a purely asynchronous system. Practical protocols (Raft, Paxos) are always safe but may stall during partitions.
- Raft won by being understandable and having good libraries, not by being fundamentally different from Multi-Paxos.
- A cluster of 2N+1 survives N failures. Five nodes tolerate two failures and is the common sweet spot for production.
- The leader is a throughput and latency bottleneck. Sharding into many Raft groups (multi-raft) is how CockroachDB and TiKV scale writes horizontally.
- Distributed locks without fencing tokens are unsafe. Treat the lock as a performance hint and guard writes with a monotonic token the resource checks.
- If you are reaching for consensus per request, you probably do not need strong consistency at that layer. Push consensus down to metadata and coordination; let the data path use weaker guarantees where acceptable.
