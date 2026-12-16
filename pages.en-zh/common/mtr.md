# mtr

## English introduction

> Matt's Traceroute: combined traceroute and ping tool.
> More information: <https://bitwizard.nl/mtr>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Traceroute to a host and continuously ping all intermediary hops:

`mtr {{host}}`

- EN (no matching Chinese example): Disable IP address and host name mapping:

`mtr -n {{host}}`

- EN (no matching Chinese example): Generate output after pinging each hop 10 times:

`mtr -w {{host}}`

- EN (no matching Chinese example): Force IP IPv4 or IPV6:

`mtr -4 {{host}}`

- EN (no matching Chinese example): Wait for a given time (in seconds) before sending another packet to the same hop:

`mtr -i {{seconds}} {{host}}`

- EN (no matching Chinese example): Display the Autonomous System Number (ASN) for each hop:

`mtr --aslookup {{hostname}}`
