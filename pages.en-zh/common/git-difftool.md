# git difftool

## English introduction

> Show file changes using external diff tools. Accepts the same options and arguments as `git diff`.
> See also: `git diff`.
> More information: <https://git-scm.com/docs/git-difftool>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List available diff tools:

`git difftool --tool-help`

- EN (no matching Chinese example): Set the default diff tool to meld:

`git config --global diff.tool "{{meld}}"`

- EN (no matching Chinese example): Use the default diff tool to show staged changes:

`git difftool --staged`

- EN (no matching Chinese example): Use a specific tool (opendiff) to show changes since a given commit:

`git difftool --tool={{opendiff}} {{commit}}`
