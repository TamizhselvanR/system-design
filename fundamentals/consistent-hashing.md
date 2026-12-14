# 🔘 Consistent Hashing Cheat Sheet

## TL;DR

| Problem | Naive `hash(key) % N` remaps ~all keys when N changes |
| --- | --- |
| Idea | Hash both nodes and keys onto a ring; a key belongs to the **next node clockwise** |
| Add/remove a node | Only ~**K/N** keys move (K keys, N nodes) |
| Skew fix | **Virtual nodes**: each physical node owns 100-256 ring positions |
| Replication | Store on the next R distinct nodes clockwise |
| Used by | DynamoDB, Cassandra, Memcached clients, CDNs, load balancers |
| Alternatives | Rendezvous (HRW) hashing, Jump consistent hash, slot tables (Redis Cluster: 16384 slots) |

## Contents
1. [The problem](#1-the-problem)
2. [The ring](#2-the-ring)
3. [Virtual nodes](#3-virtual-nodes)
4. [Add / remove a node](#4-adding-and-removing-a-node)
5. [Where it is used](#5-where-it-is-used)
6. [Code sketch](#6-code-sketch)
7. [Interview Gotchas](#interview-gotchas)
8. [Related](#related)

## 1. The Problem

With `server = hash(key) % N`, going from N=4 to N=5 changes the owner of about **80%** of keys. For a cache, that is a mass miss storm hitting the DB. For a database, it is a huge data migration.

## 2. The Ring

```mermaid
flowchart LR
    subgraph Ring["Hash ring 0 to 2^32-1 (clockwise)"]
        direction LR
        A["Node A @ 10"] --> B["Node B @ 40"] --> C["Node C @ 70"] --> A
    end
    K1["key1 hash=25"] -.-> B
    K2["key2 hash=55"] -.-> C
    K3["key3 hash=90"] -.-> A
```

1. Hash each node (by ID/IP) onto a ring (e.g. 0 to 2^32-1 or 2^64).
2. Hash the key onto the same ring.
3. Walk **clockwise** to the first node at or after the key's position. That node owns the key.
4. Lookup is a binary search over the sorted node positions: O(log N).

## 3. Virtual Nodes

With few nodes, positions are uneven, so one node can own a large arc.

| Without vnodes | With vnodes |
| --- | --- |
| Uneven load; adding a node steals from one neighbour only | Each node has many small arcs scattered around the ring |
| Removed node dumps its whole load on one neighbour (cascade risk) | Load spreads across many nodes |
| Cannot weight nodes | Give bigger machines more vnodes |

Typical: 100-256 vnodes per node (Cassandra historically 256, newer default 16 with better allocation). More vnodes mean better balance but more metadata and slower repair/streaming.

## 4. Adding and Removing a Node

| Event | What moves | Amount |
| --- | --- | --- |
| **Add node X** | Keys in the arcs X now owns move from their previous owners (the next clockwise nodes) | ~K/(N+1) keys |
| **Remove / crash node X** | X's keys go to the next clockwise node(s) (or replicas already holding them) | ~K/N keys |
| **Change N with `% N`** | Almost all keys | ~K × (N-1)/N |

Replication: for replication factor R, a key lives on the owner plus the next R-1 **distinct physical** nodes clockwise (skip vnodes of the same machine). When a node dies, a replica already holds the data, so reads continue.

Hot keys are not solved by the ring: one very popular key still lands on one node. Cache it or replicate the key.

## 5. Where It Is Used

| System | How |
| --- | --- |
| **DynamoDB** (Dynamo paper) | Partition key hash on a ring with vnodes and preference lists for replicas |
| **Cassandra** | Token ring, vnodes, `partitioner` (Murmur3) hashes the partition key |
| **Memcached / cache clients** (ketama) | Client-side consistent hashing across cache nodes |
| **CDNs** (Akamai originated it) | Map URLs to edge cache servers so adding servers doesn't flush all caches |
| **Load balancers** (Envoy ring hash, Maglev, HAProxy `hash-type consistent`) | Sticky routing by user/session/key |
| **Sharded databases / Kafka-ish partitioners** | Mapping keys to shards with minimal rebalancing |
| **Redis Cluster** | Not a ring: fixed 16,384 hash slots assigned to nodes (same goal, simpler resharding) |

See [Sharding & partitioning](sharding-partitioning.md) for strategy selection.

## 6. Code Sketch

```python
import bisect, hashlib

def h(s: str) -> int:
    return int(hashlib.md5(s.encode()).hexdigest(), 16)  # any uniform hash works

class HashRing:
    def __init__(self, vnodes=100):
        self.vnodes = vnodes
        self.ring = []        # sorted hash positions
        self.owner = {}       # position -> node

    def add(self, node):
        for i in range(self.vnodes):
            pos = h(f"{node}#{i}")
            bisect.insort(self.ring, pos)
            self.owner[pos] = node

    def remove(self, node):
        for i in range(self.vnodes):
            pos = h(f"{node}#{i}")
            self.ring.remove(pos)
            del self.owner[pos]

    def get(self, key, replicas=1):
        if not self.ring:
            return None
        idx = bisect.bisect(self.ring, h(key)) % len(self.ring)  # wrap around
        found = []
        while len(found) < replicas:           # next R distinct physical nodes
            node = self.owner[self.ring[idx % len(self.ring)]]
            if node not in found:
                found.append(node)
            idx += 1
        return found if replicas > 1 else found[0]

ring = HashRing()
for n in ("cache-1", "cache-2", "cache-3"):
    ring.add(n)
print(ring.get("user:42"), ring.get("user:42", replicas=2))
```

Notes: `replicas` must not exceed the node count (otherwise the loop never ends). Production code uses a faster hash (Murmur3/xxHash), a sorted array with binary search, and a lock or copy-on-write for membership changes.

## Interview Gotchas

- **"Why not modulo?"** Resizing remaps nearly all keys (cache stampede, big data move). Ring moves ~1/N.
- **"What are virtual nodes for?"** Even distribution, smoother rebalancing, weighting heterogeneous machines.
- **"What happens when a node dies?"** Its arcs fall to the next clockwise nodes; with replication, replicas serve immediately.
- **"Does it fix hot keys?"** No. Use caching, key splitting or replicas for hot keys.
- **"How do clients find the node?"** Either client-side ring with membership via gossip/ZooKeeper, or a coordinator/proxy does the lookup.
- **Membership consistency:** if clients have different ring views, keys are misrouted briefly. Use versioned membership or gossip.
- **Alternative to name:** rendezvous hashing (pick node with highest `hash(node, key)`) is simpler and equally balanced, at O(N) lookup.

## Related

- [Sharding & partitioning](sharding-partitioning.md)
- [Replication & consistency](replication-consistency.md)
- [Caching](caching.md)
- [Load balancing & gateways](load-balancing-gateways.md)
- [DynamoDB](../databases/dynamodb.md)
- [CDN](cdn.md)
