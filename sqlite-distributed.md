# Distributed SQLite options

## Architecture and integration

| Option | Write coordination | Read locality | Client contract |
|---|---|---|---|
| SQLite + Litestream | External single writer | Fully local database; restore before use | Ordinary SQLite connection; replication runs separately |
| Litestream writable VFS | External single writer | Fetch missing pages remotely; hydrate locally in background | SQLite binding configured with a native VFS extension |
| Turbolite | External single writer | Local cache plus remotely fetched page groups | Supplied `better-sqlite3` wrapper; adapter needed for Pronto |
| Haqlite | Lease-elected single writer | Local database; followers can lag | Rust library or Hrana/libSQL-compatible HTTP server; JavaScript client compatibility needs testing |
| Haqlite + Turbolite | Lease-elected single writer | Local cache plus remotely fetched pages | Haqlite integration with Turbolite underneath; Hrana router can be wired to the tiered database |
| cr-sqlite | Independent writers; CRDT merge | Local materialised state | SQLite extension plus changeset transport; adopt merge semantics |
| [SQLite Sync](https://github.com/sqliteai/sqlite-sync) | Independent writers; CRDT merge | Local SQLite replica; can lag | SQLite extension with Node package; built-in sync uses CloudSync, or build a custom transport |
| [Corrosion](https://github.com/superfly/corrosion) | Independent writers; CRDT merge | Local SQLite replica; can lag | Self-hosted agent; API for writes and local SQLite reads; Pronto likely needs an adapter |
| dqlite | Raft-elected single writer | Replicas hold data locally; SQL clients connect to leader | Custom protocol with connection-scoped transactions; driver or bridge needed |
| [Hiqlite](https://github.com/sebadob/hiqlite) | Raft-elected single writer | Local replicas by default; explicit consistent reads through leader | Async Rust client or custom remote protocol; third-party Node addon exists; transactions are predefined batches |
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
| SQLite Sync | After changes reach durable remote storage; local SQL commit does not wait for sync. Server confirmation does not mean another client has received the change |
| Corrosion | After changes reach another durable replica; the local write response does not imply remote persistence |
| dqlite | Normal successful commits are durably replicated to a Raft quorum |
| Hiqlite | With immediate log syncing on voting nodes, commits wait for a durable Raft quorum. Default `interval_200` acknowledges before disk flush and can lose acknowledged writes after power loss or a kernel panic |
| rqlite | Normal synchronous writes commit through Raft; queued writes have different acknowledgement semantics |

## Failover and recovery time

Recovery time means the time after the writer crashes until a client can successfully write again. For a warm standby, the Raft options are generally second-scale. Haqlite adds lease-expiry and storage catch-up time. Litestream and Turbolite do not provide automatic writer failover themselves.

The figures below are timing settings, not measured end-to-end guarantees. Assume healthy networking, surviving storage and an already-running replacement where the product supports one.

| Option | Automatic writer failover? | Recovery-time basis |
|---|---|---|
| SQLite + Litestream | No | Failure detection + starting replacement + restoring the database + application startup. No fixed time; database size and restore throughput matter |
| Litestream writable VFS | No | External ownership transfer + startup + loading the remote page index. Can serve before full hydration, avoiding a complete restore on the critical path |
| Turbolite | No | External ownership transfer + startup + metadata/cache loading and initial remote reads. No full download required, but no built-in failover deadline |
| Haqlite | Yes | Remaining lease lifetime + polling + lease acquisition + catch-up + client routing. Lease defaults are a 5-second TTL and 1-second polling: budget seconds, then add catch-up and routing |
| Haqlite + Turbolite | Yes | Same lease-based delay, plus tiered-storage catch-up and cold-page fetches. Lazy loading can help a cold replacement, but does not remove the lease wait |
| cr-sqlite | No leader to replace | Surviving replicas can continue local reads and writes immediately. Routing and synchronisation are separate; this is not failover to one authoritative writer |
| SQLite Sync | No leader to replace | An already-running replica can keep reading and writing locally. Client routing and task recovery add time; the documented sync path needs CloudSync to exchange changes |
| Corrosion | No leader to replace | An already-running agent can keep serving local reads and writes. Client routing and task recovery add time; peer gossip and catch-up are asynchronous |
| dqlite | Yes | Default election timer is randomised between approximately 3 and 6 seconds, followed by election completion and client reconnection. Embedding applications can tune it |
| Hiqlite | Yes | Default election timeout is 1.5 to 3 seconds, followed by election completion and client rerouting |
| rqlite | Yes | Default follower heartbeat timeout is 1 second, with randomised checking and election/retry overhead. Second-scale, not a guaranteed one-second recovery |

Sources: [Haqlite lease defaults](https://github.com/russellromney/hadb/blob/hoist-prereq-internal-lease-store/hadb/src/types.rs), [dqlite defaults](https://github.com/canonical/dqlite/blob/master/src/server.c) and [timer randomisation](https://github.com/canonical/dqlite/blob/master/src/raft/election.c), [Hiqlite defaults](https://github.com/sebadob/hiqlite/blob/main/hiqlite/src/config.rs), and [rqlite defaults](https://github.com/rqlite/rqlite/blob/master/cmd/rqlited/config_flags.go).

### Haqlite's millisecond figures are not total crash recovery

Its README lists backend-dependent “failover” figures such as 50 to 200 ms for S3. These should not be treated as an end-to-end recovery promise.

An abruptly crashed writer cannot release its lease. A replacement must first establish that ownership has expired, then catch up and become ready. A graceful handover can avoid much of that wait.

### Raft needs a surviving quorum

The election timings only help when a majority remains available. If a 3-voter cluster loses 2 voters, writes remain unavailable until quorum is restored or the cluster is explicitly recovered.

A replacement process that must boot, download a snapshot or rebuild SQLite adds more time. An already-running healthy follower usually avoids that work.

### Client recovery can dominate database recovery

An election might finish while a client is still waiting on a failed connection. Request timeouts, retry backoff, leader discovery and load-balancer checks all add time.

For Haqlite's Hrana interface, the client must reach the new leader and create a new session. Its old connection-scoped transaction does not automatically continue there.

### Pronto recovery

The relevant total is:

```text
database recovery
+ repository execution ownership
+ reconnect/open storage
+ recover unfinished Durable tasks
```

Measure successful resumption of an audit, not just leader election.

Keep recovery time separate from data loss: a replacement can become writable quickly while missing writes that had not reached durable remote storage.

## Client considerations

The client-contract column exposes the immediate integration cost. The coordination column does not by itself guarantee exclusive ownership of model execution or GitHub side effects.

Haqlite and writable Litestream VFS also carry experimental-status caveats.

### SQLite Sync

SQLite Sync provides an extension for local SQLite connections. Its [Node package example](https://github.com/sqliteai/sqlite-sync/blob/main/docs/postgresql/client.md#node---react-server-side) loads the extension with `better-sqlite3`. Pronto compatibility has not been tested.

The documented networking uses a CloudSync service between clients and a SQLite Cloud, PostgreSQL or Supabase backend. The [self-hosted PostgreSQL guide](https://github.com/sqliteai/sqlite-sync/blob/main/docs/postgresql/quickstarts/postgres.md) still registers the database with the CloudSync dashboard. Self-hosting the database does not by itself remove the service dependency. The [PostgreSQL sync stack](https://github.com/sqliteai/sqlite-sync/blob/main/docs/postgresql/README.md#current-limitations) is described as beta.

The extension also exposes [payload encode and apply functions](https://github.com/sqliteai/sqlite-sync/blob/main/API.md#payload-functions), and its [tests](https://github.com/sqliteai/sqlite-sync/blob/main/test/network_unit.c) apply payloads directly between SQLite databases. A custom transport could avoid CloudSync, but would need peer tracking, authentication, retries and recovery. No ready-made peer-to-peer deployment has been verified.

A local commit does not wait for sync. The [send status](https://github.com/sqliteai/sqlite-sync/blob/main/API.md#cloudsync_network_send_changes) `synced` confirms changes on the server; an accepted `serverVersion` alone does not. Server confirmation does not establish that another client has applied the changes, or specify the backend's power-loss durability.

Synced tables need compatible schemas across participants. The [schema guidance](https://github.com/sqliteai/sqlite-sync/blob/main/docs/schema.md) recommends globally unique primary keys and warns about foreign keys and triggers during merge. SQLite Sync also supports [block-level last-write-wins](https://github.com/sqliteai/sqlite-sync/blob/main/docs/block-lww.md) for text columns, which can preserve concurrent edits to different lines.

### Corrosion

Corrosion runs a self-hosted agent per node. It uses a [Fly-maintained cr-sqlite fork](https://github.com/superfly/cr-sqlite) and supplies peer discovery, gossip and periodic catch-up over QUIC. The fork differs from upstream cr-sqlite; their database formats are not interchangeable without migration.

Corrosion [broadcasts changes after each transaction](https://superfly.github.io/corrosion/crdts.html#corrosion-and-cr-sqlite) and separately reconciles peers to recover missed changes. The default [sync backoff](https://superfly.github.io/corrosion/config/perf.html#synchronization) is a randomized 1 to 15 seconds, controlled by `perf.min_sync_backoff` and `perf.max_sync_backoff`. The [sync loop](https://github.com/superfly/corrosion/blob/f7d8c911eea42a0290f855a6842695ae65b8eb2d/crates/corro-agent/src/agent/util.rs#L436-L479) waits after each round completes. This does not guarantee every replica catches up within 15 seconds: rounds take time and peers may be unreachable.

Clients can read the local SQLite file, but writes must go through Corrosion. [Direct writes are unsupported and are not replicated](https://github.com/superfly/corrosion/issues/366). Its [HTTP transaction API](https://superfly.github.io/corrosion/api/transactions.html) accepts batches of SQL statements. Its [PostgreSQL-wire interface](https://superfly.github.io/corrosion/api/pg.html) supports SQLite-flavoured SQL but is experimental. Pronto's driver and transaction requirements need testing against these interfaces.

Corrosion requires non-null primary keys, defaults for non-null non-primary-key columns and no unique indexes other than the primary key. Its normal schema management prohibits destructive changes such as removing a column. See the [schema constraints](https://superfly.github.io/corrosion/schema.html).

### CRDT replication and work ownership

cr-sqlite, SQLite Sync and Corrosion can accept writes on multiple replicas without coordinating. Replicas may disagree until they exchange changes. An acknowledged write on a failed node can be missing from a survivor if it has not reached another durable copy.

Merge convergence is not the same as preserving every competing value. Default column-level last-write-wins merges can discard one of two concurrent updates. In cr-sqlite, later writes can also overwrite cells from a transaction before it is synced; see [cr-sqlite transaction behaviour](https://vlcn.io/blog/how-crsqlite-transactions-work-today).

Local transactions do not make competing claims across replicas globally exclusive. For example, 2 workers can both claim an audit before either sees the other's write.

If an audit must not run concurrently, Pronto needs a separate authoritative ownership mechanism and protection for external effects. A Kubernetes Lease alone does not fence an old worker; see [Kubernetes leases and fencing](kubernetes-leases-and-fencing.md).

### Haqlite and Hiqlite

Haqlite exposes [Hrana/libSQL-compatible HTTP endpoints](https://github.com/russellromney/haqlite/blob/main/src/hrana.rs) through `haqlite serve`: `/v2/pipeline`, `/v3/pipeline` and `/v3/cursor`. Each Hrana session gets its own SQLite connection. Writes must target the leader; followers reject Hrana writes rather than forwarding them. This offers a possible JavaScript client integration without native bindings, but client compatibility has not been tested. The server currently hosts one database per process; HTTP endpoint support does not imply support for every Hrana transport or libSQL replication protocol.

The [published interface of the third-party `@statecrafting/hiqlite-native@0.2.0` Node addon](https://unpkg.com/@statecrafting/hiqlite-native@0.2.0/index.d.ts) lacks BLOB and `bigint` support. Its advertised source repository, [`statecrafting/statecrafting`](https://github.com/statecrafting/statecrafting) (directory `addon/hiqlite-native`), returned 404 when checked.
For power-loss-safe Hiqlite acknowledgement, configure `HQL_LOG_SYNC=immediate` on voting nodes. Its [log-sync documentation](https://github.com/sebadob/hiqlite/blob/main/hiqlite/src/config.rs#L91-L117) explains why default asynchronous syncing can lose acknowledged writes cluster-wide; the 200 ms interval is not a guaranteed loss bound.
