# git rev-list

## English introduction

> List revisions (commits) in reverse chronological order.
> More information: <https://git-scm.com/docs/git-rev-list>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all commits on the current branch:

`git rev-list {{HEAD}}`

- EN (no matching Chinese example): Print the latest commit that changed (add/edit/remove) a specific file on the current branch:

`git rev-list -n 1 HEAD -- {{path/to/file}}`

- EN (no matching Chinese example): List commits more recent than a specific date, on a specific branch:

`git rev-list --since={{'2019-12-01 00:00:00'}} {{branch_name}}`

- EN (no matching Chinese example): List all merge commits on a specific commit:

`git rev-list --merges {{commit}}`

- EN (no matching Chinese example): Print the number of commits since a specific tag:

`git rev-list {{tag_name}}..HEAD --count`
