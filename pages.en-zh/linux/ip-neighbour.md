# ip neighbour

## English introduction

> Neighbour/ARP tables management IP subcommand.
> More information: <https://manned.org/ip-neighbour.8>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the neighbour/ARP table entries:

`ip neighbour`

- EN (no matching Chinese example): Remove entries in the neighbour table on device `eth0`:

`sudo ip neighbour flush dev {{eth0}}`

- EN (no matching Chinese example): Perform a neighbour lookup and return a neighbour entry:

`ip neighbour get {{lookup_ip}} dev {{eth0}}`

- EN (no matching Chinese example): Add or delete an ARP entry for the neighbour IP address to `eth0`:

`sudo ip neighbour {{add|del}} {{ip_address}} lladdr {{mac_address}} dev {{eth0}} nud reachable`

- EN (no matching Chinese example): Change or replace an ARP entry for the neighbour IP address to `eth0`:

`sudo ip neighbour {{change|replace}} {{ip_address}} lladdr {{new_mac_address}} dev {{eth0}}`
