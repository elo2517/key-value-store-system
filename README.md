# Design a Key-Value Store: The Full System Design Interview Answer (CAP, Consistent Hashing, Quorums, Vector Clocks, and the Details Interviewers Probe)

This question asks you to design something in the family of Dynamo, Cassandra, or DynamoDB: a distributed hash table that spreads key-value pairs across many servers and keeps serving traffic while individual machines die. Interviewers grade the same modules nearly every time: quantified requirements, a CAP decision, data partitioning, replication, quorum reads and writes, conflict resolution, failure handling, and the storage engine. A candidate who delivers all of them in order beats one who goes deep on two and hand-waves the rest.

Below, each module gets the numbers and trade-offs you can state out loud, plus the bonus details that separate senior answers. The guide ends with a delivery order you can rehearse.

> The whole answer is a sequence of about nine moves, and each move has a standard play. If you want a structured way to drill system design and algorithm patterns in general, AlgoMonster starts with a free plan and has paid yearly and one-time Lifetime options. 👉 [check AlgoMonster's current plans and pricing](https://algo.monster/subscribe?fpr=li69)

### AlgoMonster plans at a glance

Since this guide doubles as a study plan, here is the full plan lineup, with contents confirmed from the official course pages. Pricing note below the table.

| Plan | What's included | Billing | Listed price | Get it |
| --- | --- | --- | --- | --- |
| Free | The Flowchart for mapping problems to patterns; templates, company question banks, and most lessons are locked; limited AI usage | Free | $0 | [Sign up free](https://algo.monster/subscribe?fpr=li69) |
| Pro | Foundation course, ~48 reusable templates, a curated 300-problem set, Speedrun drills, company question banks, AI coding interview practice, Low-Level Design course, LLM and Agentic Workflows courses, AI assistant, Discord community | Yearly | Varies with frequent promotions | [Get Pro yearly](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Everything in Pro, paid once, including future updates to that content | One-time | Varies with promotions | [See Pro Lifetime details](https://algo.monster/special-offer?fpr=li69) |

On price: the official site runs sales often, so any printed number ages fast. A 2024 Reddit thread recorded the yearly plan dropping from $297 to $89 during a promotion, and third-party deal trackers in late 2026 list Pro around $69 per year with a one-time Lifetime option near $99. Treat the checkout page as the real number and confirm it before paying. Specialized courses developed with external partners, such as Quant SWE Interview Prep, are sold separately from the main plans.

## Step 1: Requirements and capacity estimates

Open with numbers, not adjectives. A concrete skeleton:

- **Scale:** 100 TB of data and billions of keys. At a 2 KB average object size, that's roughly 50 billion records.
- **Throughput:** 100,000 queries per second, assuming a 50/50 read-write split.
- **Latency:** under 10 ms at the 99th percentile for reads and writes.
- **Availability:** 99.999% ("five nines"), prioritizing availability over consistency by default, tunable per workload.
- **Durability:** zero data loss, with three copies on distinct physical nodes.
- **Scalability:** horizontal. Add commodity servers without service disruption.

The derived numbers show you can do arithmetic under pressure. Replication triples raw storage to 300 TB. At 2 KB per request, incoming bandwidth is about 200 MB/s, and write replication alone pushes roughly 300 MB/s of internal traffic. Assume one modern server safely handles 2 TB of disk and 5,000 QPS: storage needs 300 ÷ 2 = 150 servers, throughput needs 100,000 ÷ 5,000 = 20 servers. Storage wins, so you provision around 150 nodes.

Also state the architectural stance early: a leaderless, peer-to-peer design with no master node, scoped to a single region with multiple availability zones. Every node has identical responsibilities, which removes single points of failure.

## The API and data model

The surface is tiny: `put(key, value)`, `get(key)`, and optionally `delete(key)`. Keys are unique; values are opaque binary, so the store never inspects them. Keep keys short, since long keys cost hashing time and inflate storage. In the classic interview framing the design targets small values, under 10 KB; in practice anything from a few KB to a few MB is workable, and truly large objects belong in a blob store with the value holding a pointer. One consequence of opaque values: no partial updates. Changing a field inside a 1 MB object means reading the whole value, modifying it, and writing it back.

Name real use cases to ground the design: user sessions, shopping carts, customer preferences, bestseller lists, sales rankings, product catalogs. Amazon, Facebook, Instagram, and Netflix all moved primary-key-access workloads off traditional OLTP databases for exactly these patterns.

## CAP: pick a side and defend it

Consistency means every client sees the same data at the same time. Availability means the system responds to every request even when nodes are down. Partition tolerance means the system keeps operating through network partitions. The theorem says you get two of the three.

Since partitions are unavoidable in any real distributed system, a CA system cannot exist in practice. Your actual choice is CP versus AP, and the classic example makes it vivid: three replicas, n1, n2, n3, and n3 goes down. If you pick CP, you must block writes to n1 and n2 so the cluster never holds divergent data, which makes the system unavailable. Banks do this: a balance display returns an error rather than risk showing stale money. If you pick AP, n1 and n2 keep accepting reads and writes, possibly serving stale values, and everything syncs once the partition heals. A shopping cart works this way; nobody cancels a purchase because one replica hiccuped.

State your recommendation: AP by default with eventual consistency, tunable per request. That matches Dynamo and Cassandra, and it matches the availability-first requirement you declared in step 1.

## Partitioning: consistent hashing, not modulo

The naive approach is `hash(key) mod N` servers. Show why it breaks: with 10 mod 3 = 1 a key lands on node 1; remove one node and the modulus becomes 3, so almost every key remaps to a different node and you migrate a large share of the dataset at once. That's expensive and latency-inducing.

Consistent hashing fixes this. Hash both nodes and keys onto a conceptual ring from 0 to n−1; a key belongs to the first node clockwise from its position. Adding or removing a node now redistributes only the adjacent ring segment, so data movement stays minimal.

Add virtual nodes and you get two more properties for free. Each physical server appears on the ring many times, and a bigger machine gets more virtual nodes. That handles heterogeneous hardware and makes adding or removing capacity smooth enough to automate.

## Replication

After a key maps to a position on the ring, walk clockwise and pick the first N servers to hold copies. With N = 3, key0 landing at s1 gets replicated to s2 and s3 as well.

The node that owns a key is its coordinator, and it replicates to the next n−1 clockwise successors. That successor list is the preference list, and it carries a detail interviewers love: skip any virtual node whose physical machine already appears in the list, so three replicas never collapse onto one host.

Place replicas in different datacenters. A single datacenter fails as a unit during power events, network problems, or natural disasters, so co-located replicas share fate. Connect the datacenters with high-speed links to keep replication lag tolerable.

## Quorum: N, W, R

N is the replication factor, W the number of nodes that must acknowledge a write, R the number that must respond to a read. The four regimes:

1. **R = 1, W = N:** optimized for fast reads, since a single replica answering suffices.
2. **W = 1, R = N:** optimized for fast writes.
3. **W + R > N:** strong consistency is guaranteed. The typical configuration is N = 3, W = R = 2.
4. **W + R ≤ N:** strong consistency is not guaranteed.

Then connect this to the consistency models. Strong consistency returns the result of the most recent write but can block operations. Weak consistency may serve stale values with no promise about timing. Eventual consistency guarantees that given enough time, all replicas converge. Dynamo and Cassandra adopt eventual consistency, and it's the right recommendation here: concurrent writes are allowed to enter the system, and clients reconcile conflicting values on read. The next section explains how that reconciliation actually works.

## Conflict resolution: vector clocks

Replication creates inconsistency, and versioning is the fix. Treat every modification as a new, immutable version of the data.

A vector clock is a list of [server, version] pairs attached to each object version. When server Si writes data item D, the system increments Si's counter if an entry exists, or adds a new pair if it doesn't. Comparing two versions then tells you their relationship:

- If every counter in version X is less than or equal to its counterpart in version Y, X is an ancestor of Y. One version simply superseded the other; no conflict.
- If each side has at least one counter the other lacks, they're sibling versions and a genuine conflict exists. Resolution falls to application-specific logic or client intervention, much like Git: automatic merge when possible, human decision otherwise.

Two advanced points worth volunteering. First, vector clocks grow without bound as more servers write to an object, so you set a length threshold and drop the oldest pairs when it's exceeded. The cost is real: reconciliation becomes less precise because descendant relationships can no longer be determined accurately. The Dynamo paper notes Amazon never hit this problem in production, which makes it an acceptable trade for most companies. Second, never use wall-clock timestamps to decide conflicts. Clocks across machines can't be trusted to agree, so "the newest timestamp wins" silently corrupts data.

A simplified alternative sometimes shown in tutorials has the coordinator compare the versions returned by replicas, trust the higher one, and push the winning value to lagging nodes as a read repair. Mention it as a simplification if you use it at all; vector clocks are the standard answer.

## Failure handling

Failures are inevitable at this scale, so have a plan at three levels.

**Detection.** Each node maintains a membership table with heartbeat counters, periodically increments its own, and sends heartbeats to random peers. When a node's counter stops growing, it may be offline. One observation isn't enough: require confirmation from a second independent source before marking a node dead, then propagate the update through the membership tables. This avoids splitting the cluster over a single flaky network path.

**Temporary failures: hinted handoff.** Relax the quorum instead of failing the request. For writes, pick the first W healthy nodes clockwise on the ring; for reads, the first R healthy nodes. Offline servers are simply skipped. If s2 is down, s3 temporarily handles its traffic and holds the changes; when s2 comes back, s3 hands the data over and the replicas converge.

**Permanent failures: Merkle trees.** For replica reconciliation at scale, build a hash tree over the key space: leaf nodes store the hash of individual data buckets, non-leaf nodes store the hash of their children, and the root hash summarizes the entire dataset. To synchronize two replicas, compare root hashes first. Matching roots mean the replicas agree; a mismatch sends you recursively into child hashes until you've isolated exactly which buckets differ, and only those buckets get transferred. The win is efficiency: synchronization traffic stays proportional to the inconsistency, not to the dataset.

**Deletion: tombstones.** You cannot physically delete data the moment a client asks, because an ongoing replica sync can push the old record right back, resurrecting deleted data. Instead, write a tombstone that marks the key as dead as of a timestamp. A background compaction process later scans storage and permanently removes tombstones older than a threshold, commonly around ten days, reclaiming space only after every replica has had time to see the deletion.

## The storage engine

This is where you show you know what happens inside a node.

The write path, in order:

1. Append the record to the commit log on disk. It's an append-only file, so data survives an instant power failure.
2. Write the record to the MemTable in RAM. Fast.
3. The coordinator waits for W acknowledgments. With N = 3 and W = 2, two confirmations are enough.
4. Return success to the client, even if the third replica is still processing in the background.

MemTables flush to disk as immutable SSTables, organized as an LSM tree. That structure trades read amplification for very high write throughput, which suits this workload.

The read path has three accelerators. Check the MemTable first, so recent writes hit immediately. Keep a Block Cache of frequently read SSTable blocks in memory. And put a Bloom filter in front of the SSTables: it can say "definitely not present," letting you skip the disk entirely for absent keys, or "possibly present," in which case you pay for the lookup. False positives are possible; false negatives are not.

## Bonus points and common mistakes

The details that move you from pass to strong hire:

1. **Read repair.** While serving a read, the coordinator notices a lagging replica and pushes the newest version to it. One sentence, real credibility.
2. **Preference list dedup.** Saying you skip virtual nodes whose physical host already holds a replica shows you've thought about what virtual nodes actually are.
3. **Commit log before MemTable.** The ordering is the whole point of durability. Candidates who reverse it lose the crash-safety argument.
4. **Tombstone GC threshold.** Knowing deletes are two-phase, mark then purge, and why the purge must wait.
5. **Vector clock truncation trade-off.** Citing the Dynamo production experience when you cap the clock length signals you've read the source material.
6. **Refusing timestamps for conflict resolution.** A quiet trap many candidates fall into.
7. **Security and fairness, if time remains:** AES-256 encryption at rest for SSTables, TLS for all client-to-node and node-to-node traffic, mutual TLS with certificates so rogue servers can't join the cluster, and per-partition token-bucket rate limiting to stop a single noisy neighbor hammering one key with 50k QPS from crashing a shard.

The common mistakes cluster around the opposite behaviors: leading with an in-memory hash map and stopping there, claiming a CA system is possible, deleting data physically on request, and resolving conflicts by timestamp. Each one signals you haven't operated a distributed system, even on paper.

## How to practice this answer

This question rewards a rehearsed sequence more than raw creativity. Write out the module order, then practice delivering it end to end in 25 to 30 minutes with a whiteboard or a shared doc, saying the numbers out loud at each step. Then stress-test yourself: the interviewer will pick one module, usually quorums or vector clocks, and drill into it, so know each mechanism well enough to explain the failure it prevents.

One warning on study method: grinding a 4,000-plus problem list the way people prep LeetCode doesn't build this muscle. System design rewards recognizing which pattern a problem calls for and executing a known structure. AlgoMonster is built on exactly that idea for coding rounds, with a decision flowchart, roughly 48 reusable templates, and Speedrun drills, and it extends to design rounds with a dedicated Low-Level Design course covering object-oriented and system design questions. The free plan lets you try the flowchart before paying for anything, and you can always add LeetCode-style practice on the side once the patterns are solid. 👉 [browse AlgoMonster's full course list and current offers](https://algo.monster/special-offer?fpr=li69)

## The delivery order, condensed

If you remember one thing, remember this sequence:

1. Quantified requirements: 100 TB, 100,000 QPS, p99 under 10 ms, five nines, three replicas, ~150 storage-bound nodes.
2. API: put, get, delete; small opaque values; pointers to blob storage for big objects.
3. CAP: AP by default, tunable, with the n3 partition example and a business justification.
4. Partitioning: consistent hashing ring, virtual nodes for autoscaling and heterogeneous hardware.
5. Replication: clockwise N replicas, preference list with physical-node dedup, replicas across datacenters.
6. Quorum: N = 3, W = R = 2 as the balanced default; W + R > N for strong consistency.
7. Consistency model: eventual, with versioning and vector clocks for sibling conflicts.
8. Failures: two-source heartbeat confirmation, hinted handoff, Merkle trees, tombstones with delayed GC.
9. Storage engine: commit log, MemTable, SSTable, Block Cache, Bloom filter.
10. Close with trade-offs: what you'd tune for a read-heavy versus write-heavy workload.

Two things to confirm before you spend money on any prep platform: the current checkout price, since promotions change it frequently, and whether the plan you pick actually covers the design-track content you need rather than just algorithm drills. 👉 [open AlgoMonster's plans page and confirm today's pricing](https://algo.monster/subscribe?fpr=li69)
