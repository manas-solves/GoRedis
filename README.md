# redis-go

A Redis-inspired in-memory database implemented in Go to explore the internal architecture of high-performance key-value stores.

The project implements the Redis Serialization Protocol (RESP), RDB persistence, master-replica replication, transactions, streams, pub/sub messaging, sorted sets, and geospatial indexing using custom data structures.

> This project is intended as an educational implementation of Redis internals rather than a production-ready replacement.

---

## Features

### Networking & Protocol
- TCP server implementation
- RESP (Redis Serialization Protocol) parser and encoder
- Concurrent client handling using goroutines
- Command validation with Redis-compatible error responses

### Core Data Types
- Strings
- Lists
- Streams
- Sorted Sets
- Geospatial indexes

### Persistence
- Redis RDB file parser
- Snapshot loading during startup
- TTL persistence
- Redis-compatible CRC64 checksum

### Replication
- Master-replica replication
- PSYNC handshake
- REPLCONF support
- WAIT command
- Replica offset tracking

### Transactions
- MULTI
- EXEC
- DISCARD
- Transaction command queue

### Streams
- XADD
- XRANGE
- XREAD
- Auto-generated stream IDs
- Blocking reads
- Stream ID validation

### Pub/Sub
- SUBSCRIBE
- UNSUBSCRIBE
- PUBLISH
- Subscriber state management

### Sorted Sets
- ZADD
- ZREM
- ZRANGE
- ZRANK
- ZSCORE
- ZCARD

### Geospatial
- GEOADD
- GEOPOS
- GEODIST
- GEOSEARCH
- Redis-compatible 52-bit geohash encoding
- Haversine distance calculation

### Expiration
- Active expiration
- Lazy expiration
- EX/PX support

---

# Architecture

```
                        Client
                           │
                      TCP Connection
                           │
                           ▼
                  RESP Command Parser
                           │
                           ▼
                  Command Dispatcher
                           │
      ┌────────────┬─────────────┬─────────────┐
      ▼            ▼             ▼             ▼
  KV Store      Streams      Replication    Pub/Sub
      │            │
      │            ▼
      │       Radix Tree
      │
      ▼
  Data Types
      │
      ├── Strings
      ├── Lists
      ├── Sorted Sets
      │      │
      │      ├── Skip List
      │      └── Hash Map
      │
      └── Geospatial Index
             │
             └── 52-bit Geohash
```

---

# Repository Structure

```
.
├── main.go            # Server entry point and command execution
├── kvstore.go         # In-memory database and expiration logic
├── resp.go            # RESP parser and serializer
├── replication.go     # Master-replica synchronization
├── rdb.go             # Redis RDB parser
├── stream.go          # Redis Streams
├── radix_tree.go      # Compressed radix tree implementation
├── skiplist.go        # Probabilistic skip list
├── sorted_set.go      # Sorted Set implementation
├── geospatial.go      # Geospatial indexing
├── pubsub.go          # Publish/Subscribe
├── crc64.go           # Redis CRC64 checksum
├── empty.rdb          # Embedded RDB snapshot
└── go.mod
```

---

# Supported Commands

| Category | Commands |
|----------|----------|
| Basic | PING, ECHO |
| Strings | SET, GET, INCR |
| Lists | LPUSH, RPUSH, LPOP, LLEN, LRANGE, BLPOP |
| Transactions | MULTI, EXEC, DISCARD |
| Streams | XADD, XRANGE, XREAD |
| Replication | INFO, REPLCONF, PSYNC, WAIT |
| Persistence | CONFIG GET, KEYS |
| Pub/Sub | SUBSCRIBE, UNSUBSCRIBE, PUBLISH |
| Sorted Sets | ZADD, ZRANGE, ZRANK, ZREM, ZCARD, ZSCORE |
| Geospatial | GEOADD, GEOPOS, GEODIST, GEOSEARCH |

---

# Build

```bash
git clone <this-repository>
cd redis-go

go build .
```

Run

```bash
./redis-go
```

Run with an RDB snapshot

```bash
./redis-go --dir ./data --dbfilename dump.rdb
```

Run as a replica

```bash
./redis-go --replicaof localhost 6379
```

---

# Example Usage

```text
SET language Go
GET language

LPUSH numbers one two three
LRANGE numbers 0 -1

ZADD leaderboard 150 Alice
ZADD leaderboard 210 Bob
ZRANGE leaderboard 0 -1

XADD events * type login user Alice
XRANGE events - +

GEOADD cities 77.5946 12.9716 Bangalore
GEODIST cities Bangalore Delhi

SUBSCRIBE news
PUBLISH news "Hello Subscribers!"
```

---

# Implementation Highlights

### RESP Parser

Implements the Redis Serialization Protocol from scratch, supporting command parsing directly from TCP streams and serializing Redis-compatible responses.

---

### Redis-Compatible RDB Parser

Implements Redis' binary RDB format including:

- Variable-length integer encoding
- Auxiliary metadata
- Database selection
- Key expiration
- Embedded snapshots
- CRC64 verification

---

### Master–Replica Replication

Implements Redis replication primitives including:

- PSYNC handshake
- REPLCONF negotiation
- Replica offset tracking
- WAIT synchronization
- Full synchronization using RDB snapshots

---

### Streams using Compressed Radix Trees

Redis Streams are backed by a compressed radix tree keyed by stream IDs.

This enables:

- Efficient prefix compression
- Ordered traversal
- Fast range queries
- Blocking reads

---

### Sorted Sets using Skip Lists

Sorted Sets combine two data structures:

- Hash Map for O(1) member lookup
- Skip List for ordered traversal

This mirrors Redis' own implementation and enables efficient rank and range operations.

---

### Geospatial Indexing

Implements Redis-compatible geospatial indexing by encoding longitude and latitude into a 52-bit geohash stored as the score of a sorted set.

Distance calculations use the Haversine formula.

---

### Expiration

Implements both expiration strategies used by Redis.

**Lazy expiration**

Expired keys are removed when accessed.

**Active expiration**

A background cleanup routine periodically samples keys with TTLs and removes expired entries.

---

# Design Goals

The project focuses on understanding how Redis is implemented internally rather than reproducing every Redis command.

Particular emphasis was placed on:

- Binary protocol implementation
- Network programming
- Custom data structures
- Distributed systems concepts
- Persistence
- Concurrency
- Efficient in-memory storage

---

# Limitations

This project intentionally omits many production Redis features including:

- Cluster mode
- Append Only File (AOF)
- Lua scripting
- Redis Modules
- ACLs
- Persistence optimizations
- Memory eviction policies

These were excluded to keep the implementation focused on Redis' core architecture.

---

# References

- Redis Source Code
- Redis Protocol Specification (RESP)
- Redis RDB File Format
- Redis Streams Documentation
- Redis Geospatial Index Documentation
