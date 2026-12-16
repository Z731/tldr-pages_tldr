# tcpdump

## English introduction

> Dump traffic on a network.
> More information: <https://www.tcpdump.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List available network interfaces:

`tcpdump -D`

- EN (no matching Chinese example): Capture the traffic of a specific interface:

`tcpdump -i {{eth0}}`

- EN (no matching Chinese example): Capture all TCP traffic showing contents (ASCII) in console:

`tcpdump -A tcp`

- EN (no matching Chinese example): Capture the traffic from or to a host:

`tcpdump host {{www.example.com}}`

- EN (no matching Chinese example): Capture the traffic from a specific interface, source, destination and destination port:

`tcpdump -i {{eth0}} src {{192.168.1.1}} and dst {{192.168.1.2}} and dst port {{80}}`

- EN (no matching Chinese example): Capture the traffic of a network:

`tcpdump net {{192.168.1.0/24}}`

- EN (no matching Chinese example): Capture all traffic except traffic over port 22 and save to a dump file:

`tcpdump -w {{dumpfile.pcap}} port not {{22}}`

- EN (no matching Chinese example): Read from a given dump file:

`tcpdump -r {{dumpfile.pcap}}`
