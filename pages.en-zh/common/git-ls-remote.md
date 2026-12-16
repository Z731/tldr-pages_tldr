# git ls-remote

## English introduction

> Git command for listing references in a remote repository based on name or URL.
> If no name or URL are given, then the configured upstream branch will be used, or remote origin if the former is not configured.
> More information: <https://git-scm.com/docs/git-ls-remote>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show all references in the default remote repository:

`git ls-remote`

- EN (no matching Chinese example): Show only heads references in the default remote repository:

`git ls-remote --heads`

- EN (no matching Chinese example): Show only tags references in the default remote repository:

`git ls-remote --tags`

- EN (no matching Chinese example): Show all references from a remote repository based on name or URL:

`git ls-remote {{repository_url}}`

- EN (no matching Chinese example): Show references from a remote repository filtered by a pattern:

`git ls-remote {{repository_name}} "{{pattern}}"`
