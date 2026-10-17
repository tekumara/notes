# Distributed SQLite options

## Architecture and integration

| Option | Write coordination | Read locality | Client contract |
|---|---|---|---|
| SQLite + Litestream | External single writer | Fully local database; restore before use | Ordinary SQLite connection; replication runs separately |
| Litestream writable VFS | External single writer | Fetch missing pages remotely; hydrate locally in background | SQLite binding configured with a native VFS extension |
| Turbolite | External single writer | Local cache plus remotely fetched page groups | Supplied `better-sqlite3` wrapper; adapter needed for Pronto |
| Haqlite | Lease-elected single writer | Local database; followers can lag | Rust library or server API; Node integration needed |
| Haqlite + Turbolite | Lease-elected single writer | Local cache plus remotely fetched pages | Haqlite integration with Turbolite underneath |
| cr-sqlite | Independent writers; CRDT merge | Local materialised state | SQLite extension plus changeset transport; adopt merge semantics |
| dqlite | Raft-elected single writer | Replicas hold data locally; SQL clients connect to leader | Custom protocol with connection-scoped transactions; driver or bridge needed |
| rqlite | Raft-elected single writer | Replicas hold data locally; reads use leader or local replica, depending on consistency setting | HTTP SQL batches; transactions confined to one request |

“External single writer” means your application or deployment must enforce exclusive ownership across machines. Local SQLite locks do not provide that coordination.

## Acknowledgement durability

Check this separately because configuration can change the answer.

| Option | When is a successful write durable beyond its machine? |
|---|---|
| SQLite + Litestream | After asynchronous replication reaches remote storage—not necessarily when SQL commit returns |
| Litestream writable VFS | After buffered changes upload—not necessarily when SQL commit returns |
| Turbolite | According to checkpoint/flush policy; an ordinary SQL commit is not necessarily remotely durable |
| Haqlite, including with Turbolite | Default background replication leaves a loss window; Cloud mode documents waiting for remote persistence |
| cr-sqlite | After changes reach another durable replica; local commit does not imply remote persistence |
| dqlite | Normal successful commits are durably replicated to a Raft quorum |
| rqlite | Normal synchronous writes commit through Raft; queued writes have different acknowledgement semantics |

## Pronto considerations

The client-contract column exposes the immediate integration cost. The coordination column does not by itself guarantee exclusive ownership of model execution or GitHub side effects.

Haqlite and writable Litestream VFS also carry experimental-status caveats.
