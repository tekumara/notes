# git remotes

## Synchronizing changes between repositories

Unlike centralized version control systems that have a client that is very different from a server, Git repositories are all basically equal and you simply synchronize between them.

Once you have a Git repository you can tell Git to either push any data that you have that is not in the remote repository up, or you can ask Git to fetch differences down from the other repo. Likewise, the remote repo can pull changes from your repo (same as pushing to the remote repo) and vice versa.

You can do this any time and it does not have to correspond with a commit or anything else. Generally you will do a number of commits locally, then fetch data from the online shared repository you cloned the project from to get up to date, merge any new work into the stuff you did, then push your changes back up.

Fetch/pull and push operations occur on branches between two repositories.

A _fast forward push_ sends a commit that is a descendant of the remote's HEAD.

## git remote

`git remote` - list, add and delete remote repositories. These are not necessary, but help make remote operations easier by mapping a remote URLs to an easy to remember alias.

`git remote -v` list remote aliases and their details  
`git remote add origin git@github.com:tekumara/delme-git.git` add a remote alias called _origin_
`git remote set-url origin git@github.com:tekumara/delme-git.git` change the remote URL for _origin_
`git push fork1 cc4c0a6:feat1` pushes commit cc4c0a6 to _feat1_ branch on remote _fork1_. Useful we you want to push a commit that is not the local HEAD.

## git push

`git push upstream featureX` push current branch HEAD to specific remote branch  
`git push origin --delete featureY` delete the origin remote branch _featureX_
`git push -u origin --all` push all branches to origin, and add upstream tracking branches
`git push origin HEAD:main` push current HEAD to orign main, fast-forward only.


## git fetch

Fetch will update local remote tracking branches (eg: _remotes/origin/master_) to match their remote branch, retrieving any commits that aren't already stored locally.

The branches to fetch from a remote by default, and the corresponding local remote tracking branch is configured by the [fetch refspec](https://git-scm.com/book/be/v2/Git-Internals-The-Refspec), ie: `remote.<remote-name>.fetch`, see `git config`. Example defaults, for two remotes, one called _origin_ and the other called _upstream_:

```
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
remote.upstream.fetch=+refs/heads/*:refs/remotes/upstream/*
```

`git fetch` fetch the latest commits on all remotes onto their respective local remote tracking branch.  
`git fetch origin` fetching the latest commits from the origin remote onto its local remote tracking branch.  
`git fetch origin master` fetch the latest commits on origin/master to the remote tracking branch _remotes/origin/master_. Local master will not be merged.  
`git fetch upstream master:master` fetch _upstream/master_ and do a fast-forward merge of local master.  
`git fetch -f upstream master:master` fetch _upstream/master_ and reset local master to point to it.  
`git fetch --all --prune` removes all obsolete tracking branches. Useful after branches have been deleted on the remote.

## git pull (a fetch and merge)

`git pull` fetch and merge

Show which branches are tracking which remote branches:

```sh
git branch -vv
```

or

```sh
git remote show origin
```

Extract org and repo name for origin (requires ripgrep):

```sh
git config --get remote.origin.url | rg "(?:git@|https://)[^:/]+[:/](.*).git" -o -r "\$1"
```

## branch config

To fetch all [config for a branch](https://git-scm.com/docs/git-config) named `feat1`:

```sh
git config --get-regexp 'branch\.feat1\.'
```

### Upstream/tracking configuration

- `branch.<name>.merge`: together with `branch.<name>.remote`, defines the upstream branch. Its value is a ref on that remote, such as `refs/heads/main`. Determines what pull merges by default. May also affect push see `push.default` ([ref](https://mincong.io/2018/05/02/git-upstream-tracking/)).
- `branch.<name>.remote` is the remote used with `branch.<name>.merge` to define the upstream for fetch/pull, eg: `origin`. Also used for push, unless overridden (see `pushRemote`).

`git branch --set-upstream-to=<upstream> [<branch>]` sets which branch `<branch>` tracks, ie: it sets `branch.<name>.remote` and ` branch.<name>.merge` derived on the local ref `<upstream>`.

### Push override

- `branch.<name>.pushRemote`: overrides the branch’s normal remote for pushing. Commonly used in a fork workflow, ie: pull changes from the project’s repository, then push your work to your own fork.
 
Use `git push --dry-run --porcelain` to see where a push will land.

### @{upstream}

`@{upstream}` (or its short alias `@{u}`) is a revision shorthand that refers to the local remote-tracking branch configured for your current local branch. You can also qualify another branch, eg: `feat1@{u}` means feat1’s upstream. `@{upstream}` is resolved by using `branch.<name>.remote` and `branch.<name>.merge` to find the corresponding local remote-tracking ref. For example, `refs/heads/main` on `origin` maps to `refs/remotes/origin/main`. Errors if there is no remote-tracking branch. This happens when there is no fetch relevant refspec, so git fetch won't create the tracking branch. This is typical for `refs/pull/*/head`, or when the remote is a url and not named (like `origin`), because they aren't usually covered by the fetch refspec (see `remote.origin.fetch` above).


## Troubleshooting

> warning: symbolic ref is dangling: refs/remotes/origin/HEAD

Usually remotes/origin/HEAD -> origin/master.

The origin/HEAD reference is optional and represents the default branch on the remote. It only acts as a shortcut: If it exists and points to origin/master, you can use specific simply origin where you would otherwise specify origin/master.

To fix use `git remote set-head origin -a`. This will query the remote to determine its HEAD, and then set remotes/origin/HEAD to that.
Alternatively `git remote set-head origin master` will set remotes/origin/HEAD to origin/master.
`git branch -a -l | grep HEAD` will show you what remotes/origin/HEAD is set to.

After fixing this you may need to remove the gc log:

```
rm .git/gc.log
```
