# git apply

## English introduction

> Apply a patch to files and/or to the index.
> More information: <https://git-scm.com/docs/git-apply>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print messages about the patched files:

`git apply --verbose {{path/to/file}}`

- EN (no matching Chinese example): Apply and add the patched files to the index:

`git apply --index {{path/to/file}}`

- EN (no matching Chinese example): Apply a remote patch file:

`curl {{https://example.com/file.patch}} | git apply`

- EN (no matching Chinese example): Output diffstat for the input and apply the patch:

`git apply --stat --apply {{path/to/file}}`

- EN (no matching Chinese example): Apply the patch in reverse:

`git apply --reverse {{path/to/file}}`

- EN (no matching Chinese example): Store the patch result in the index without modifying the working tree:

`git apply --cache {{path/to/file}}`
