# apt-key

## English introduction

> Key management utility for the APT Package Manager on Debian and Ubuntu.
> Note: `apt-key` is now deprecated (except for the use of `apt-key del` in maintainer scripts).
> More information: <https://manpages.debian.org/latest/apt/apt-key.8.html>.

## 中文介绍

> Debian 和 Ubuntu 上的 APT 软件包管理器的密钥管理工具。
> 更多信息：<https://manpages.debian.org/latest/apt/apt-key.8.html>.

## Command examples

- EN: List trusted keys:

`apt-key list`

- 中文：列出可信密钥：

`apt-key list`

- EN: Add a key to the trusted keystore:

`apt-key add {{public_key_file.asc}}`

- 中文：向可信密钥库中添加一个密钥：

`apt-key add {{密钥文件.asc}}`

- EN: Delete a key from the trusted keystore:

`apt-key del {{key_id}}`

- 中文：从可信密钥库中移除一个密钥：

`apt-key del {{密钥 id}}`

- EN: Add a remote key to the trusted keystore:

`wget -qO - {{https://host.tld/filename.key}} | apt-key add -`

- 中文：向可信密钥库中添加一个远程密钥：

`wget -qO - {{https://host.tld/filename.key}} | apt-key add -`

- EN: Add a key from keyserver with only key id:

`apt-key adv --keyserver {{pgp.mit.edu}} --recv {{KEYID}}`

- 中文：指定密钥 ID, 从密钥服务器中添加一个密钥：

`apt-key adv --keyserver {{pgp.mit.edu}} --recv {{密钥 id}}`
