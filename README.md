# redis-go

A Redis-inspired in-memory database implemented in Go to explore the internal architecture of high-performance key-value stores. The project implements the Redis Serialization Protocol (RESP), RDB persistence, replication, streams, pub/sub messaging, sorted sets, and geospatial indexing using custom data structures.

> This project is intended as an educational implementation of Redis internals rather than a production-ready replacement.

---

## Features

### Networking
- TCP server implementation
- RESP (Redis Serialization Protocol) parser and encoder
- Concurrent client handling using goroutines

### Data Types
- Strings
- Lists
- Streams
- Sorted Sets
- Geospatial indexes

### Persistence
- RDB snapshot parsing
- Database loading from RDB files
- Key expiration support
- CRC64 checksum verification

### Replication
- Master–Replica replication
- PSYNC handshake
- REPLCONF
- WAIT command support

### Transactions
- MULTI
- EXEC
- DISCARD

### Publish / Subscribe
- Channel subscriptions
- Message broadcasting

### Streams
- XADD
- XRANGE
- XREAD
- Blocking reads
- Auto-generated stream IDs

### Sorted Sets
- ZADD
- ZREM
- ZRANGE
- ZRANK
- ZCARD
- ZSCORE

### Geospatial Commands
- GEOADD
- GEOPOS
- GEODIST
- GEOSEARCH

---

# Architecture

```
                     Clients
                        │
                        ▼
               TCP Server (RESP)
                        │
                        ▼
              Command Dispatcher
                        │
        ┌───────────────┼────────────────┐
        ▼               ▼                ▼
   Key-Value Store   Replication      Pub/Sub
        │
        ├──────────────┐
        ▼              ▼
    Sorted Sets      Streams
        │              │
     Skip List     Radix Tree
```

---

# Data Structures

| Feature | Implementation |
|----------|----------------|
| Key-Value Store | Hash Map |
| Lists | Dynamic Slices |
| Sorted Sets | Skip List + Hash Map |
| Streams | Compressed Radix Tree |
| Geospatial Index | 52-bit Geohash |
| Expiration | Active + Lazy Expiration |

---

# Supported Commands

## General

- PING
- ECHO
- INFO
- CONFIG
- KEYS

## Strings

- SET
- GET
- INCR

## Lists

- LPUSH
- RPUSH
- LPOP
- LLEN
- LRANGE
- BLPOP

## Transactions

- MULTI
- EXEC
- DISCARD

## Replication

- PSYNC
- REPLCONF
- WAIT

## Pub/Sub

- SUBSCRIBE
- PUBLISH
- UNSUBSCRIBE

## Streams

- XADD
- XRANGE
- XREAD

## Sorted Sets

- ZADD
- ZREM
- ZRANGE
- ZRANK
- ZCARD
- ZSCORE

## Geospatial

- GEOADD
- GEOPOS
- GEODIST
- GEOSEARCH

---

# Building

## Requirements

- Go 1.24+

## Clone

```bash
git clone https://github.com/manas-solves/redis-go.git
cd redis-go
```

## Run

```bash
go run .
```

---

# Design Highlights

- Implements the Redis Serialization Protocol (RESP) from scratch.
- Uses a custom skip list implementation for sorted sets.
- Uses a compressed radix tree to index stream entries.
- Implements Redis-compatible geohash encoding for geospatial queries.
- Supports concurrent client handling using goroutines, channels, and read-write mutexes.
- Implements both active and lazy key expiration strategies.
- Includes an RDB parser capable of loading persisted Redis snapshots.

---

# Future Work

- Append Only File (AOF) persistence
- Partial resynchronization
- Cluster support
- Lua scripting
- HyperLogLog
- Bitmaps
- LRU/LFU eviction policies
- Redis Sentinel compatibility

