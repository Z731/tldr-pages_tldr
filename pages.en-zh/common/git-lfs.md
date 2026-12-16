# git lfs

## English introduction

> Work with large files in Git repositories.
> More information: <https://git-lfs.github.com>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize Git LFS:

`git lfs install`

- EN (no matching Chinese example): Track files that match a glob:

`git lfs track '{{*.bin}}'`

- EN (no matching Chinese example): Change the Git LFS endpoint URL (useful if the LFS server is separate from the Git server):

`git config -f .lfsconfig lfs.url {{lfs_endpoint_url}}`

- EN (no matching Chinese example): List tracked patterns:

`git lfs track`

- EN (no matching Chinese example): List tracked files that have been committed:

`git lfs ls-files`

- EN (no matching Chinese example): Push all Git LFS objects to the remote server (useful if errors are encountered):

`git lfs push --all {{remote_name}} {{branch_name}}`

- EN (no matching Chinese example): Fetch all Git LFS objects:

`git lfs fetch`

- EN (no matching Chinese example): Checkout all Git LFS objects:

`git lfs checkout`
