# git diff

## English introduction

> Show changes to tracked files.
> More information: <https://git-scm.com/docs/git-diff>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show unstaged, uncommitted changes:

`git diff`

- EN (no matching Chinese example): Show all uncommitted changes (including staged ones):

`git diff HEAD`

- EN (no matching Chinese example): Show only staged (added, but not yet committed) changes:

`git diff --staged`

- EN (no matching Chinese example): Show changes from all commits since a given date/time (a date expression, e.g. "1 week 2 days" or an ISO date):

`git diff 'HEAD@{3 months|weeks|days|hours|seconds ago}'`

- EN (no matching Chinese example): Show only names of changed files since a given commit:

`git diff --name-only {{commit}}`

- EN (no matching Chinese example): Output a summary of file creations, renames and mode changes since a given commit:

`git diff --summary {{commit}}`

- EN (no matching Chinese example): Compare a single file between two branches or commits:

`git diff {{branch_1}}..{{branch_2}} [--] {{path/to/file}}`

- EN (no matching Chinese example): Compare different files from the current branch to other branch:

`git diff {{branch}}:{{path/to/file2}} {{path/to/file}}`
