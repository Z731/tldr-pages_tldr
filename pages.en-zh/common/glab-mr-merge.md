# glab mr merge

## English introduction

> Merge GitLab merge requests.
> More information: <https://glab.readthedocs.io/en/latest/mr/merge.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Merge the merge request associated with the current branch interactively:

`glab mr merge`

- EN (no matching Chinese example): Merge the specified merge request, interactively:

`glab mr merge {{mr_number}}`

- EN (no matching Chinese example): Merge the merge request, removing the branch on both the local and the remote:

`glab mr merge --remove-source-branch`

- EN (no matching Chinese example): Squash the current merge request into one commit with the message body and merge:

`glab mr merge --squash --message="{{commit_message_body}}"`

- EN (no matching Chinese example): Display help:

`glab mr merge --help`
