# Redis-Style Key-Value Store with Primary-Backup Failover

A simplified Redis-style key-value database in Go, built to test a primary-backup replication protocol for disaster recovery.

## How it works
- A **primary** server handles reads and writes.
- A **backup** server is kept in sync through periodic handoffs of the primary's data.
- A **ping server** manages both. It tracks which servers are alive, assigns the primary and backup roles, and promotes idle machines when one fails.

| Component | Where |
|---|---|
| Key-value server (primary or backup role) | `src/database` |
| Ping server (role manager) | `src/ping-server` |

## Why
The design follows the primary-backup approach in Bressoud and Schneider's paper on [hypervisor-based fault tolerance](https://css.csail.mit.edu/6.824/2014/papers/bressoud-hypervisor.pdf), a staple of MIT's 6.824 distributed-systems course. The goal was a protocol simple enough that a larger system could adopt it for automatic recovery.

## Results and lessons
- All core logic is implemented, and every test case passes.
- As more edge cases surfaced, the protocol grew more complex than a good protocol should. That was the main lesson.
- The ping server is a single point of failure. A consensus protocol such as Paxos would remove it.

## Background
Built in 2019 during a research project guided by MIT's distributed-systems labs. It's a learning and research project, not production code.
