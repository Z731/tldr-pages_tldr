# ip address

## English introduction

> IP Address management subcommand.
> More information: <https://manned.org/ip-address>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List network interfaces and their associated IP addresses:

`ip address`

- EN (no matching Chinese example): Filter to show only active network interfaces:

`ip address show up`

- EN (no matching Chinese example): Display information about a specific network interface:

`ip address show dev {{eth0}}`

- EN (no matching Chinese example): Add an IP address to a network interface:

`ip address add {{ip_address}} dev {{eth0}}`

- EN (no matching Chinese example): Remove an IP address from a network interface:

`ip address delete {{ip_address}} dev {{eth0}}`

- EN (no matching Chinese example): Delete all IP addresses in a given scope from a network interface:

`ip address flush dev {{eth0}} scope {{global|host|link}}`
