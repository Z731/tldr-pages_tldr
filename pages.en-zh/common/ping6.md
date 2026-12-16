# ping6

## English introduction

> Send ICMP ECHO_REQUEST packets to network hosts via IPv6 address.
> More information: <https://manned.org/ping6>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Ping a host:

`ping6 {{host}}`

- EN (no matching Chinese example): Ping a host only a specific number of times:

`ping6 -c {{count}} {{host}}`

- EN (no matching Chinese example): Ping a host, specifying the interval in seconds between requests (default is 1 second):

`ping6 -i {{seconds}} {{host}}`

- EN (no matching Chinese example): Ping a host without trying to lookup symbolic names for addresses:

`ping6 -n {{host}}`

- EN (no matching Chinese example): Ping a host and ring the bell when a packet is received (if your terminal supports it):

`ping6 -a {{host}}`
