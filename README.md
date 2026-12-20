<div align="center">

# Redis-Style Key-Value Store with Primary-Backup Failover

**A replicated key-value store in Go, tested against crashes, dropped messages and network partitions**

![Go](https://img.shields.io/badge/Go-net%2Frpc-00ADD8?logo=go&logoColor=white)
![Replication](https://img.shields.io/badge/replication-primary--backup-555555)
![Context](https://img.shields.io/badge/built-2019-555555)

</div>

When one server holds the data, the data dies with it. This store keeps a live backup. A ping server tracks which machines are alive and assigns the primary and backup roles, the primary copies every change to the backup before it confirms the write, and a request log makes sure a retried write is never applied twice. All the core logic is implemented and every test scenario passed.

## At a glance
| | |
|---|---|
| **Problem** | Keep a key-value store available when a server fails, without ever letting two servers act as primary at the same time. |
| **Approach** | A ping server moves through numbered views (primary, backup, idle spare) based on heartbeats, and only moves on once the current primary acknowledges the view. The primary forwards each change and its request log to the backup, and a new backup copies the full database before it can take over. |
| **Result** | All test scenarios passed when it was built: 8 for the ping server and 13 for the store, covering unreliable networks, concurrent writes, repeated crashes and partitions. |
| **Stack** | Go, `net/rpc` over Unix sockets |
| **Context** | Built in 2019 for my Hunter College capstone, supervised by Dr. Soumik Dey, as a research project guided by MIT's 6.824 distributed-systems labs and Bressoud and Schneider's paper on [hypervisor-based fault tolerance](https://css.csail.mit.edu/6.824/2014/papers/bressoud-hypervisor.pdf). |

## How this repo was made
The code is mine, written in 2019 for my Hunter College capstone, supervised by Dr. Soumik Dey, guided by MIT's 6.824 labs and built on the lab's skeleton. I updated this README from the original, which is available below, in collaboration with Claude.

## How it works
```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary
    participant B as Backup
    participant V as Ping server
    P->>V: Ping every 100 ms
    B->>V: Ping every 100 ms
    V-->>P: Current view: primary and backup
    C->>P: Put(key, value)
    P->>B: Forward the change and the request log
    B-->>P: OK
    P-->>C: OK
    Note over V: The primary misses 5 pings in a row
    V-->>B: New view: you are the primary
    C->>B: Get(key)
    B-->>C: value
```
1. **Heartbeats.** Every server pings the ping server every 100 ms and gets back the current view: a view number, the primary and the backup.
2. **Failover.** If the primary or backup misses 5 pings in a row, or a backup is missing and an idle server is available, the ping server moves to a new view. It waits until the primary has acknowledged the current view first, so two servers never act as primary at once.
3. **State transfer.** A new backup copies the full database and the request log from the primary before it can take over.
4. **Writes.** The primary forwards each change and its request log to the backup before it answers the client. A server that's no longer primary in the current view refuses requests.
5. **Safe retries.** Every request carries the client's ID and a request number. The request log catches repeats, so a retried `Put` is applied at most once.

## Tested failure scenarios
| Component | Scenarios |
|---|---|
| Ping server (8) | First primary · first backup · backup takes over when the primary fails · a restarted server becomes the backup · an idle third server becomes the backup · a restarted primary is treated as dead · waits for the primary to acknowledge the view · an uninitialized server can't become primary |
| Key-value store (13) | Single primary, no backup · adding a backup · primary failure · killing the last server · at-most-once `Put` on an unreliable network · `Put` right after a backup failure · `Put` right after a primary failure · concurrent `Put`s to one key, on reliable and unreliable networks · repeated failures and restarts, on reliable and unreliable networks · an old primary doesn't serve `Get`s · a partitioned old primary doesn't complete `Get`s |

## Run the tests
The code predates Go modules, so the tests run in GOPATH mode, with each package under the import name the code expects.
```bash
git clone https://github.com/Shane-Lester100/Redis-Like-Key-Value-Database-Clone.git
cd Redis-Like-Key-Value-Database-Clone
export GOPATH="$(mktemp -d)" GO111MODULE=off
mkdir -p "$GOPATH/src"
cp -r src/ping-server "$GOPATH/src/viewservice"
cp -r src/database "$GOPATH/src/pbservice"
(cd "$GOPATH/src/viewservice" && go test)
(cd "$GOPATH/src/pbservice" && go test)
```

## Project structure
```text
src/
├── ping-server/      # package viewservice: tracks live servers and assigns views
│   ├── server.go     # heartbeats, failover rules, the acknowledgment rule
│   ├── client.go     # Ping, Get and Primary calls
│   └── common.go     # the View type, ping interval and dead-ping threshold
└── database/         # package pbservice: the replicated key-value store
    ├── server.go     # primary and backup roles, forwarding, state transfer, the request log
    ├── client.go     # client with retries: Get, Put, PutHash
    └── common.go     # request and reply types
```
Each package also has its test suite in `test_test.go`.

## Design decisions
- **One coordinator for roles.** The ping server is the single source of truth for who is primary, which keeps the replicas simple. The trade-off is that the ping server is a single point of failure. A consensus protocol such as Paxos would remove it.
- **Views advance only after acknowledgment.** That rule is what prevents two primaries from serving at the same time after a partition.
- **Copy everything, then forward.** Copying the full database to a new backup is easy to reason about, but it gets expensive as the data grows.
- **Retries are safe by design.** Request IDs and the request log turn an unreliable network into at-most-once writes.

## What I'd do next
- Replace the ping server with a replicated configuration service (Paxos or Raft), so there's no single point of failure.
- Forward individual operations instead of full copies, and garbage-collect the request log. The code already marks where.
- Persist data to disk, so restarting everything doesn't lose it.

---
<sub>Built by <b>Shane Lester</b>, data analytics director building AI products for pricing, billing and data quality. <a href="https://www.linkedin.com/in/shane-l">LinkedIn</a> · <a href="https://github.com/Shane-Lester100">GitHub</a></sub>

<details>
<summary><b>Original README (2019)</b></summary>

# Redis-like Key-Value Database Clone

This is a simplified key-value database implementation similar to Redis. The focus was to create a simple protocol that can be implemented in complicated systems for disaster recovery to provide fault tolerance using a simple primary backup strategy. The inspiration to create this protocol was from [this](https://css.csail.mit.edu/6.824/2014/papers/bressoud-hypervisor.pdf) academic paper which implemented this idea in hypervisors to provide automatic disaster recovery in virtual machines. 

## Protocol and System Architecture

The protocol was based on a periodic handoff of the primary server's data to a backup server kept in sync by a ping server. The ping server was the central manager of the two servers and would have the task of assigning roles to idle hardware. Although the ping server was a single point of failure if the protocol worked well a protocol like Paxos could be implemented for fault tolerance of the manager.

## Current State Of Project

Although all the core logic was implemented and all test cases were passed, the protocol turned out to be overly complex and impractical. 

Unfortunately, as more edge cases were found, the protocol's implementation became more and more complicated to the point where it is no longer feasible. A good protocol should stay relatively simple even with edge cases but this one became more and more complex.

The last update to this project was in December 2019.


</details>
