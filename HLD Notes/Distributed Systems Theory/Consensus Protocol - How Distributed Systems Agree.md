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
- 