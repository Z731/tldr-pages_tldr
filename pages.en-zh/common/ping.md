# ping

## English introduction

> Send ICMP ECHO_REQUEST packets to network hosts.
> More information: <https://manned.org/ping>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Ping host:

`ping {{host}}`

- EN (no matching Chinese example): Ping a host only a specific number of times:

`ping -c {{count}} {{host}}`

- EN (no matching Chinese example): Ping host, specifying the interval in seconds between requests (default is 1 second):

`ping -i {{seconds}} {{host}}`

- EN (no matching Chinese example): Ping host without trying to lookup symbolic names for addresses:

`ping -n {{host}}`

- EN (no matching Chinese example): Ping host and ring the bell when a packet is received (if your terminal supports it):

`ping -a {{host}}`

- EN (no matching Chinese example): Also display a message if no response was received:

`ping -O {{host}}`
