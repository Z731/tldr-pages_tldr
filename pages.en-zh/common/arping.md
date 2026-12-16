# arping

## English introduction

> Discover and probe hosts in a network using the ARP protocol.
> Useful for MAC address discovery.
> More information: <https://github.com/ThomasHabets/arping>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Ping a host by ARP request packets:

`arping {{host_ip}}`

- EN (no matching Chinese example): Ping a host on a specific interface:

`arping -I {{interface}} {{host_ip}}`

- EN (no matching Chinese example): Ping a host and stop at the first reply:

`arping -f {{host_ip}}`

- EN (no matching Chinese example): Ping a host a specific number of times:

`arping -c {{count}} {{host_ip}}`

- EN (no matching Chinese example): Broadcast ARP request packets to update neighbours' ARP caches:

`arping -U {{ip_to_broadcast}}`

- EN (no matching Chinese example): Detect duplicated IP addresses in the network by sending ARP requests with a 3 second timeout:

`arping -D -w {{3}} {{ip_to_check}}`
