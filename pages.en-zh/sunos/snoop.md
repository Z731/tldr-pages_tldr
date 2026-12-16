# snoop

## English introduction

> Network packet sniffer.
> SunOS equivalent of tcpdump.
> More information: <https://www.unix.com/man-page/sunos/1m/snoop>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Capture packets on a specific network interface:

`snoop -d {{e1000g0}}`

- EN (no matching Chinese example): Save captured packets in a file instead of displaying them:

`snoop -o {{filename}}`

- EN (no matching Chinese example): Display verbose protocol layer summary of packets from a file:

`snoop -V -i {{filename}}`

- EN (no matching Chinese example): Capture network packets that come from a hostname and go to a given port:

`snoop to port {{port}} from host {{hostname}}`

- EN (no matching Chinese example): Capture and show a hex-dump of network packets exchanged between two IP addresses:

`snoop -x0 -p4 {{ip_address_1}} {{ip_address_2}}`
