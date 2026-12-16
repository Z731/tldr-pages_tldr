# ipset

## English introduction

> A tool to create IP sets for firewall rules.
> More information: <https://manned.org/ipset>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create an empty IP set which will contain IP addresses:

`ipset create {{set_name}} hash:ip`

- EN (no matching Chinese example): Destroy a specific IP set:

`ipset destroy {{set_name}}`

- EN (no matching Chinese example): Add an IP address to a specific set:

`ipset add {{set_name}} {{192.168.1.25}}`

- EN (no matching Chinese example): Delete a specific IP address from a set:

`ipset del {{set_name}} {{192.168.1.25}}`

- EN (no matching Chinese example): Save an IP set:

`ipset save {{set_name}} > {{path/to/ip_set}}`
