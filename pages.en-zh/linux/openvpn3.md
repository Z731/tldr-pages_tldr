# openvpn3

## English

> OpenVPN 3 Linux client.
> More information: <https://community.openvpn.net/openvpn/wiki/OpenVPN3Linux>.

- Start a new VPN session:

`openvpn3 session-start --config {{path/to/config.conf}}`

- List established sessions:

`openvpn3 sessions-list`

- Disconnect the currently established session started with given configuration:

`openvpn3 session-manage --config {{path/to/config.conf}} --disconnect`

- Import VPN configuration:

`openvpn3 config-import --config {{path/to/config.conf}}`

- List imported configurations:

`openvpn3 configs-list`

## 中文

> OpenVPN 3 Linux 客户端。
> 更多信息：<https://community.openvpn.net/openvpn/wiki/OpenVPN3Linux>.

- 打开一个新的 VPN 会话：

`openvpn3 session-start --config {{路径/到/config.conf}}`

- 列出已建立的会话：

`openvpn3 sessions-list`

- 断开当前建立的以给定配置开始的会话：

`openvpn3 session-manage --config {{路径/到/config.conf}} --disconnect`

- 导入 VPN 配置：

`openvpn3 config-import --config {{路径/到/config.conf}}`

- 列出导入的配置：

`openvpn3 configs-list`
