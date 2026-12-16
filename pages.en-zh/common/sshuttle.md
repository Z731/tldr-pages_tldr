# sshuttle

## English introduction

> Transparent proxy server that tunnels traffic over an SSH connection.
> Doesn't require root or any special setup on the remote SSH server, though root access on the local machine is prompted for.
> More information: <https://manned.org/sshuttle>.

## 中文介绍

> 通过 ssh 连接传输流量的透明代理服务器。
> 不需要管理员或远程 ssh 服务器上的任何特殊设置。
> 更多信息：<https://manned.org/sshuttle>.

## Command examples

- EN: Forward all IPv4 TCP traffic via a remote SSH server:

`sshuttle --remote={{username}}@{{sshserver}} {{0.0.0.0/0}}`

- 中文：通过远程 ssh 服务器转发所有 IPv4 TCP 流量：

`sshuttle --remote={{用户名}}@{{服务器名}} {{0.0.0.0/0}}`

- EN: Also forward all DNS traffic to the server's default DNS resolver:

`sshuttle --dns --remote={{username}}@{{sshserver}} {{0.0.0.0/0}}`

- 中文：转发所有 IPv4 TCP 和 DNS 流量：

`sshuttle --dns --remote={{用户名}}@{{服务器名}} {{0.0.0.0/0}}`

- EN (no matching Chinese example): Forward all traffic except that which is bound for a specific subnet:

`sshuttle --remote={{username}}@{{sshserver}} {{0.0.0.0/0}} --exclude {{192.168.0.1/24}}`

- EN: Use the tproxy method to forward all IPv4 and IPv6 traffic:

`sshuttle --method=tproxy --remote={{username}}@{{sshserver}} {{0.0.0.0/0}} {{::/0}} --exclude={{your_local_ip_address}} --exclude={{ssh_server_ip_address}}`

- 中文：使用 tproxy 方法转发所有 IPv4 和 IPv6 流量：

`sudo sshuttle --method=tproxy --remote={{用户名}}@{{服务器名}} {{0.0.0.0/0}} {{::/0}} --exclude={{你本地 IP 地址}} --exclude={{SSH 服务器的 IP 地址}}`
