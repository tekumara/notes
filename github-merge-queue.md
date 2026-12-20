# github merge queues

## Why

Use a merge queue when PRs must be tested against the latest `main`, but frequent changes make contributors spend too much time updating their branches and rerunning checks.

The queue moves this integration work from individual contributors to GitHub. Contributors still need to resolve genuine merge conflicts.

## How

A merge queue adds an **additional** validation stage between PR checks and merging into `main`. This stage runs on on a temporary merge-group commit that combines the PR with the latest `main` and any earlier changes in the queue.

A PR must pass branch protection rules (eg: being approved and required checks) before entering the queue. The same required checks must also pass (ie: succeed or skip) on the merge group commit. Checks can be skipped using an `if` conditional.

A merge queue will eject a PR if it has merge conflicts with the latest main or another queued change, or it does not pass a required check. This feedback is delayed, ie: it comes after the first stage of PR approval and checks. But the advantage is its integrated with the latest main (and other queued commits).

By contrast, normal PR checks may run against a branch that is behind `main`. Enabling **Require branches to be up to date before merging** prevents this, but forces contributors to update their branches whenever `main` changes. Disable this setting when using a merge queue so the queue can perform the final integration check instead. Contributors will still need to resolve genuine merge conflicts.

Auto-merge lets you mark a PR to merge automatically once it has the required approvals and checks. You do not need to return and merge it manually. The button is labelled **Enable auto-merge**. When a merge queue is required, the equivalent button is labelled **Merge when ready**.

## Tradeoffs

Failures (including conflicts) in the merge queue are more costly than failures during initial PR checks. They only become evident after approval, and the fix commit must go through another PR cycle including re-approval if dismiss stale reviews is enabled). Merge queues bet that failures are less common than manually keeping PRs up to date.

## Which checks to run in the merge queue?

Merge queues should be automatic. The desirable experience is:

> Review accepted → enqueue → walk away.

Failures in the merge queue are more expensive to fix than failures during initial PR checks, especially when they require another approval cycle. But merge queue checks provide more accurate integrated feedback and avoid repeated rebasing to keep PRs up to date.

Repeating merge queue checks on main is redundant. 

## Queue controls

Merge queues are bounded in batch size and concurrency slots. PR and main workflows run independently, subject only to their own concurreny runner limits.

### Queue admission

A PR enters the queue after it meets the repository requirements. These can include required checks, approvals and conflict resolution.

There is no maximum queue length setting. Any number of eligible PRs can wait.

### Concurrent builds

Concurrent builds limits how many queued positions GitHub validates at once.

With 3 concurrent builds, GitHub can validate these speculative candidates:

```text
Build 1: main + A
Build 2: main + A + B
Build 3: main + A + B + C
```

Higher concurrency improves throughput but uses more runners. If A fails, GitHub removes it and rebuilds affected candidates without it.

### PRs per merge

Maximum PRs per merge limits how many validated PRs GitHub can include in one update to `main`.

With a maximum of 1:

```text
main ← A
main ← B
main ← C
```

This creates 3 pushes to `main`. Workflows triggered by those pushes run 3 times.

With a maximum of 3:

```text
main ← A + B + C
```

This can create one push to `main` and one deployment containing all 3 changes.

The related settings are:

- minimum PRs: how many GitHub waits for before forming a combined merge
- maximum PRs: the largest combined merge allowed
- wait time: how long GitHub waits for the minimum before proceeding with fewer

Batching amortises expensive CI, but larger groups make failure attribution harder.

### Separate releases

This configuration validates ahead but merges and deploys each PR separately:

```text
Concurrent builds:     2
Minimum PRs:           1
Maximum PRs per merge: 1
```

### Batch releases

This configuration attempts to merge 3 PRs together. After 10 minutes, GitHub may proceed with fewer:

```text
Concurrent builds:     3
Minimum PRs:           3
Maximum PRs per merge: 3
Wait time:             10 minutes
```

### Opportunistic batch releases

This starting configuration validates up to 3 queue positions at once. It can merge up to 3 PRs in one deployment without delaying a lone PR:

```text
Concurrent builds:     3
Minimum PRs:           1
Maximum PRs per merge: 3
```

## References

- [What is a merge queue, and does your team need one?](https://graphite.com/blog/what-is-a-merge-queue)
- [Github Merge Queue in action](https://pierreraffa.medium.com/github-merge-queue-f25203f46220)
- [GitHub Merge Queue (matklad)](https://matklad.github.io/2023/06/18/GitHub-merge-queue.html)
