# Kubernetes leases coordinate work but do not provide fencing

Kubernetes leases help cooperating replicas choose a leader and recover when it stops renewing. They do not prevent an old leader from continuing to act.

The [client-go leader-election implementation in leaderelection.go](https://github.com/kubernetes/client-go/blob/master/tools/leaderelection/leaderelection.go) states:

> This implementation does not guarantee that only one client is acting as a leader (a.k.a. fencing).

## What leases provide

Kubernetes serialises updates to the Lease object. Cooperating replicas use it to select a leader, renew leadership and take over after a timeout.

This supports several useful patterns:

- normally running one active worker, with standby replicas ready to take over
- avoiding redundant reconciliation, polling or cache refreshes
- selecting a worker while the destination separately enforces write safety
- recording heartbeats, such as [Kubernetes node heartbeats](https://kubernetes.io/docs/concepts/architecture/leases/)

## Why overlapping work is still possible

```text
A acquires leadership.
A pauses for longer than the lease timeout.
B acquires leadership and starts working.
A resumes and continues its old work.
```

The Lease does not revoke A's database access, API credentials or ability to modify storage. A delayed request can also arrive after leadership changes.

Checking leadership before every operation does not close the gap. A process can pause between the check and the operation.

## Where correctness must come from

If overlap is harmless, leader election can simply reduce wasted work. If overlap could corrupt state, the destination must enforce safety.

Possible protections include:

- fencing tokens: the destination atomically checks a leadership generation with each write and rejects stale generations
- transactions, locks or conditional writes enforced by the protected resource
- uniqueness constraints or idempotency keys for duplicate effects

The protection must match the failure mode. Deduplicating an operation does not necessarily prevent a stale leader from overwriting newer state.

## Rule of thumb

Use a Kubernetes Lease for “normally one active worker, with failover”.

Do not use a Lease alone to guarantee that 2 workers can never produce overlapping effects. Leader election chooses who should act; fencing prevents a stale leader from successfully acting.
