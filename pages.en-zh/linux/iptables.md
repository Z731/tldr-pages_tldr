# iptables

## English introduction

> Program that allows configuration of tables, chains and rules provided by the Linux kernel firewall.
> More information: <https://www.netfilter.org/projects/iptables/>.

## 中文介绍

> 可用于配置 Linux 内核防火墙提供的过滤表、规则链和规则的程序。
> 更多信息：<https://www.netfilter.org/projects/iptables/>.

## Command examples

- EN: View chains, rules, and packet/byte counters for the filter table:

`sudo iptables -vnL`

- 中文：查看过滤表的规则链、规则以及数据包/字节计数器：

`sudo iptables -vnL`

- EN: Set chain policy rule:

`sudo iptables -P {{chain}} {{rule}}`

- 中文：设定规则链策略规则：

`sudo iptables -P {{规则链}} {{规则}}`

- EN: Append rule to chain policy for IP:

`sudo iptables -A {{chain}} -s {{ip}} -j {{rule}}`

- 中文：追加规则到 IP 的规则链策略：

`sudo iptables -A {{规则链}} -s {{ip}} -j {{规则}}`

- EN: Append rule to chain policy for IP considering protocol and port:

`sudo iptables -A {{chain}} -s {{ip}} -p {{protocol}} --dport {{port}} -j {{rule}}`

- 中文：追加规则到 IP 的规则链策略（考虑协议与端口）：

`sudo iptables -A {{规则链}} -s {{ip}} -p {{协议}} --dport {{端口}} -j {{规则}}`

- EN (no matching Chinese example): Add a NAT rule to translate all traffic from the `192.168.0.0/24` subnet to the host's public IP:

`sudo iptables -t {{nat}} -A {{POSTROUTING}} -s {{192.168.0.0/24}} -j {{MASQUERADE}}`

- EN: Delete chain rule:

`sudo iptables -D {{chain}} {{rule_line_number}}`

- 中文：删除规则链中的规则：

`sudo iptables -D {{规则链}} {{规则所在行号}}`

- EN: Save iptables configuration of a given table to a file:

`sudo iptables-save -t {{tablename}} > {{path/to/iptables_file}}`

- 中文：将指定过滤表的 iptables 配置保存到文件中：

`sudo iptables-save -t {{过滤表名}} > {{iptables_文件路径}}`

- EN: Restore iptables configuration from a file:

`sudo iptables-restore < {{path/to/iptables_file}}`

- 中文：从文件中还原 iptables 配置：

`sudo iptables-restore < {{iptables_文件路径}}`
