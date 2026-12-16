# ip

## English introduction

> Show / manipulate routing, devices, policy routing and tunnels.
> Some subcommands such as `ip address` have their own usage documentation.
> More information: <https://www.man7.org/linux/man-pages/man8/ip.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List interfaces with detailed info:

`ip address`

- EN (no matching Chinese example): List interfaces with brief network layer info:

`ip -brief address`

- EN (no matching Chinese example): List interfaces with brief link layer info:

`ip -brief link`

- EN (no matching Chinese example): Display the routing table:

`ip route`

- EN (no matching Chinese example): Show neighbors (ARP table):

`ip neighbour`

- EN (no matching Chinese example): Make an interface up/down:

`ip link set {{interface}} up/down`

- EN (no matching Chinese example): Add/Delete an IP address to an interface:

`ip addr add/del {{ip}}/{{mask}} dev {{interface}}`

- EN (no matching Chinese example): Add a default route:

`ip route add default via {{ip}} dev {{interface}}`
