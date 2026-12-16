# tcptraceroute

## English introduction

> A traceroute implementation using TCP packets.
> More information: <https://github.com/mct/tcptraceroute>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Trace the route to a host:

`tcptraceroute {{host}}`

- EN (no matching Chinese example): Specify the destination port and packet length in bytes:

`tcptraceroute {{host}} {{destination_port}} {{packet_length}}`

- EN (no matching Chinese example): Specify the local source port and source address:

`tcptraceroute {{host}} -p {{source_port}} -s {{source_address}}`

- EN (no matching Chinese example): Set the first and maximum TTL:

`tcptraceroute {{host}} -f {{first_ttl}} -m {{max_ttl}}`

- EN (no matching Chinese example): Specify the wait time and number of queries per hop:

`tcptraceroute {{host}} -w {{wait_time}} -q {{number_of_queries}}`

- EN (no matching Chinese example): Specify the interface:

`tcptraceroute {{host}} -i {{interface}}`
