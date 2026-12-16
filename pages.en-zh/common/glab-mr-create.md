# glab mr create

## English introduction

> Manage GitLab merge requests from the command-line.
> More information: <https://glab.readthedocs.io/en/latest/mr/create.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Interactively create a merge request:

`glab mr create`

- EN (no matching Chinese example): Create a merge request, determining the title and description from the commit messages of the current branch:

`glab mr create --fill`

- EN (no matching Chinese example): Create a draft merge request:

`glab mr create --draft`

- EN (no matching Chinese example): Create a merge request specifying the target branch, title, and description:

`glab mr create --target-branch {{target_branch}} --title "{{title}}" --description "{{description}}"`

- EN (no matching Chinese example): Start opening a merge request in the default web browser:

`glab mr create --web`
