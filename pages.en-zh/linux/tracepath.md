# tracepath

## English introduction

> Trace the path to a network host discovering MTU along this path.
> More information: <https://manned.org/tracepath>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): A preferred way to trace the path to a host:

`tracepath -p {{33434}} {{host}}`

- EN (no matching Chinese example): Specify the initial destination port, useful with non-standard firewall settings:

`tracepath -p {{destination_port}} {{host}} `

- EN (no matching Chinese example): Print both hostnames and numerical IP addresses:

`tracepath -b {{host}}`

- EN (no matching Chinese example): Specify a maximum TTL (number of hops):

`tracepath -m {{max_hops}} {{host}}`

- EN (no matching Chinese example): Specify the initial packet length (defaults to 65535 for IPv4 and 128000 for IPv6):

`tracepath -l {{packet_length}} {{host}}`

- EN (no matching Chinese example): Use only IPv6 addresses:

`tracepath -6 {{host}}`
