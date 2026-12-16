# openvpn3

## English introduction

> OpenVPN 3 Linux client.
> More information: <https://community.openvpn.net/openvpn/wiki/OpenVPN3Linux>.

## 中文介绍

> OpenVPN 3 Linux 客户端。
> 更多信息：<https://community.openvpn.net/openvpn/wiki/OpenVPN3Linux>.

## Command examples

- EN: Start a new VPN session:

`openvpn3 session-start --config {{path/to/config.conf}}`

- 中文：打开一个新的 VPN 会话：

`openvpn3 session-start --config {{路径/到/config.conf}}`

- EN: List established sessions:

`openvpn3 sessions-list`

- 中文：列出已建立的会话：

`openvpn3 sessions-list`

- EN: Disconnect the currently established session started with given configuration:

`openvpn3 session-manage --config {{path/to/config.conf}} --disconnect`

- 中文：断开当前建立的以给定配置开始的会话：

`openvpn3 session-manage --config {{路径/到/config.conf}} --disconnect`

- EN: Import VPN configuration:

`openvpn3 config-import --config {{path/to/config.conf}}`

- 中文：导入 VPN 配置：

`openvpn3 config-import --config {{路径/到/config.conf}}`

- EN: List imported configurations:

`openvpn3 configs-list`

- 中文：列出导入的配置：

`openvpn3 configs-list`
