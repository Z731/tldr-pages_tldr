# ip route show

## English introduction

> Display subcommand for IP Routing table management.
> More information: <https://manned.org/ip-route>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the routing table:

`ip route show`

- EN (no matching Chinese example): Display the main routing table (same as first example):

`ip route show {{main|254}}`

- EN (no matching Chinese example): Display the local routing table:

`ip route show table {{local|255}}`

- EN (no matching Chinese example): Display all routing tables:

`ip route show table {{all|unspec|0}}`

- EN (no matching Chinese example): List routes from a given device only:

`ip route show dev {{eth0}}`

- EN (no matching Chinese example): List routes within a given scope:

`ip route show scope link`

- EN (no matching Chinese example): Display the routing cache:

`ip route show cache`

- EN (no matching Chinese example): Display only IPv6 or IPv4 routes:

`ip {{-6|-4}} route show`
