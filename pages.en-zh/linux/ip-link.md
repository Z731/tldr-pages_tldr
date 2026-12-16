# ip link

## English introduction

> Manage network interfaces.
> More information: <https://man7.org/linux/man-pages/man8/ip-link.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show information about all network interfaces:

`ip link`

- EN (no matching Chinese example): Show information about a specific network interface:

`ip link show {{ethN}}`

- EN (no matching Chinese example): Bring a network interface up or down:

`ip link set {{ethN}} {{up|down}}`

- EN (no matching Chinese example): Give a meaningful name to a network interface:

`ip link set {{ethN}} alias "{{LAN Interface}}"`

- EN (no matching Chinese example): Change the MAC address of a network interface:

`ip link set {{ethN}} address {{ff:ff:ff:ff:ff:ff}}`

- EN (no matching Chinese example): Change the MTU size for a network interface to use jumbo frames:

`ip link set {{ethN}} mtu {{9000}}`
