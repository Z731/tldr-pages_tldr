# git-imerge

## English introduction

> Perform a merge or rebase between two Git branches incrementally.
> Conflicts between branches are tracked down to pairs of individual commits, to simplify conflict resolution.
> More information: <https://github.com/mhagger/git-imerge>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start imerge-based rebase (checkout the branch to be rebased, first):

`git imerge rebase {{branch_to_rebase_onto}}`

- EN (no matching Chinese example): Start imerge-based merge (checkout the branch to merge into, first):

`git imerge merge {{branch_to_be_merged}}`

- EN (no matching Chinese example): Show ASCII diagram of in-progress merge or rebase:

`git imerge diagram`

- EN (no matching Chinese example): Continue imerge operation after resolving conflicts (`git add` the conflicted files, first):

`git imerge continue --no-edit`

- EN (no matching Chinese example): Wrap up imerge operation, after all conflicts are resolved:

`git imerge finish`

- EN (no matching Chinese example): Abort imerge operation, and return to the previous branch:

`git-imerge remove && git checkout {{previous_branch}}`
