# GitHub PRs

## Understanding the diff

A pull request has two related comparisons.

The Commits tab shows commits reachable from the compare branch but not the base branch. This is equivalent to [`git log base-ref..compare-ref`](git-log.md#ranges).

The Files changed tab shows the net change the pull request would introduce. GitHub uses a three-dot diff:

```bash
git diff base-ref...compare-ref
```

This compares the merge base of both branches with the compare branch tip. It is not a combined patch from the commits shown in the Commits tab.

A three-dot diff can show a change already present on the current base branch when the same change was made independently on both branches. Merging the base branch into the compare branch makes the base tip the merge base. The three-dot and two-dot diffs then show the same changes.

See [GitHub's three-dot and two-dot diff comparisons](https://docs.github.com/en/pull-requests/reference/branches#three-dot-and-two-dot-git-diff-comparisons).
