# dvc diff

## English introduction

> Show changes in DVC tracked file and directories.
> More information: <https://dvc.org/doc/command-reference/diff>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compare DVC tracked files from different Git commits, tags, and branches w.r.t the current workspace:

`dvc diff {{commit_hash/tag/branch}}`

- EN (no matching Chinese example): Compare the changes in DVC tracked files from 1 Git commit to another:

`dvc diff {{revision_b}} {{revision_a}}`

- EN (no matching Chinese example): Compare DVC tracked files, along with their latest hash:

`dvc diff --show-hash {{commit}}`

- EN (no matching Chinese example): Compare DVC tracked files, displaying the output as JSON:

`dvc diff --show-json --show-hash {{commit}}`

- EN (no matching Chinese example): Compare DVC tracked files, displaying the output as Markdown:

`dvc diff --show-md --show-hash {{commit}}`
