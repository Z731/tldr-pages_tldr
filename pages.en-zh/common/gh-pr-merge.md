# gh pr merge

## English introduction

> Merge GitHub pull requests.
> More information: <https://cli.github.com/manual/gh_pr_merge>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Merge the pull request associated with the current branch interactively:

`gh pr merge`

- EN (no matching Chinese example): Merge the specified pull request, interactively:

`gh pr merge {{pr_number}}`

- EN (no matching Chinese example): Merge the pull request, removing the branch on both the local and the remote:

`gh pr merge --delete-branch`

- EN (no matching Chinese example): Merge the current pull request with the specified merge strategy:

`gh pr merge --{{merge|squash|rebase}}`

- EN (no matching Chinese example): Merge the current pull request with the specified merge strategy and commit message:

`gh pr merge --{{merge|squash|rebase}} --subject {{commit_message}}`

- EN (no matching Chinese example): Squash the current pull request into one commit with the message body and merge:

`gh pr merge --squash --body="{{commit_message_body}}"`

- EN (no matching Chinese example): Display help:

`gh pr merge --help`
