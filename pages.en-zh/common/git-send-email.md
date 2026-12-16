# git send-email

## English introduction

> Send a collection of patches as emails.
> Patches can be specified as files, directions, or a revision list.
> More information: <https://git-scm.com/docs/git-send-email>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send the last commit in the current branch:

`git send-email -1`

- EN (no matching Chinese example): Send a given commit:

`git send-email -1 {{commit}}`

- EN (no matching Chinese example): Send multiple (e.g. 10) commits in the current branch:

`git send-email {{-10}}`

- EN (no matching Chinese example): Send an introductory email message for the patch series:

`git send-email -{{number_of_commits}} --compose`

- EN (no matching Chinese example): Review and edit the email message for each patch you're about to send:

`git send-email -{{number_of_commits}} --annotate`
