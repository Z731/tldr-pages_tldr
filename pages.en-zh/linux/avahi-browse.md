# avahi-browse

## English

> Displays services and hosts exposed on the local network via mDNS/DNS-SD.
> Avahi is compatible with Bonjour (Zeroconf) found in Apple devices.
> More information: <https://www.avahi.org/>.

- List all services available on the local network along with their addresses and ports while ignoring local ones:

`avahi-browse --all --resolve --ignore-local`

- List all domains:

`avahi-browse --browse-domains`

- Limit the search to a particular domain:

`avahi-browse --all --domain={{domain}}`

## 中文

> 显示通过 mDNS/DNS-SD 暴露在本地网络的服务和主机。
> Avahi 与苹果设备的 Bonjour（Zeroconf）兼容。
> 更多信息：<https://www.avahi.org/>.

- 列出本地网络中的所有服务和他们的地址与端口，忽略他们本地的地址和端口：

`avahi-browse --all --resolve --ignore-local`

- 列出所有的域名：

`avahi-browse --browse-domains`

- 只搜索一个特定的域名：

`avahi-browse --all --domain={{domain}}`
