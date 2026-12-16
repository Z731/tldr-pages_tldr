# ssh-add

## English introduction

> Manage loaded ssh keys in the ssh-agent.
> Ensure that ssh-agent is up and running for the keys to be loaded in it.
> More information: <https://man.openbsd.org/ssh-add>.

## 中文介绍

> 在 ssh 代理中管理加载的 ssh 密钥。
> 需要确保 ssh 代理已启动并正在运行以加载其中的密钥。
> 更多信息：<https://man.openbsd.org/ssh-add>.

## Command examples

- EN: Add the default ssh keys in `~/.ssh` to the ssh-agent:

`ssh-add`

- 中文：将 `~/.ssh` 中的默认 ssh 密钥添加到 `ssh` 代理：

`ssh-add`

- EN: Add a specific key to the ssh-agent:

`ssh-add {{path/to/private_key}}`

- 中文：向 ssh 代理添加指定密钥：

`ssh-add {{目录 / 私钥文件}}`

- EN: List fingerprints of currently loaded keys:

`ssh-add -l`

- 中文：列出当前加载的密钥的指纹：

`ssh-add -l`

- EN: Delete a key from the ssh-agent:

`ssh-add -d {{path/to/private_key}}`

- 中文：从 ssh 代理中删除密钥：

`ssh-add -d {{目录 / 私钥文件}}`

- EN: Delete all currently loaded keys from the ssh-agent:

`ssh-add -D`

- 中文：从 ssh 代理中删除所有当前已有的密钥：

`ssh-add -D`

- EN: Add a key to the ssh-agent and the keychain:

`ssh-add -K {{path/to/private_key}}`

- 中文：向 ssh 代理和密钥链添加密钥：

`ssh-add -K {{目录 / 私钥文件}}`
