# ip route

## English introduction

> IP Routing table management subcommand.
> More information: <https://manned.org/ip-route>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the routing table:

`ip route {{show|list}}`

- EN (no matching Chinese example): Add a default route using gateway forwarding:

`sudo ip route add default via {{gateway_ip}}`

- EN (no matching Chinese example): Add a default route using `eth0`:

`sudo ip route add default dev {{eth0}}`

- EN (no matching Chinese example): Add a static route:

`sudo ip route add {{destination_ip}} via {{gateway_ip}} dev {{eth0}}`

- EN (no matching Chinese example): Delete a static route:

`sudo ip route del {{destination_ip}} dev {{eth0}}`

- EN (no matching Chinese example): Change or replace a static route:

`sudo ip route {{change|replace}} {{destination_ip}} via {{gateway_ip}} dev {{eth0}}`

- EN (no matching Chinese example): Show which route will be used by the kernel to reach an IP address:

`ip route get {{destination_ip}}`
