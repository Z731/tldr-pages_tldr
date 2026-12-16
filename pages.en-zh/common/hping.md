# hping

## English introduction

> Command-line oriented TCP/IP packet assembler and analyzer.
> Inspired by the `ping` command.
> More information: <https://www.hping.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Ping localhost over TCP:

`hping3 {{localhost}}`

- EN (no matching Chinese example): Ping an IP address over TCP on a specific port:

`hping3 -p {{80}} -S {{192.168.1.1}}`

- EN (no matching Chinese example): Ping an IP address over UDP on port 80:

`hping3 --udp -p {{80}} -S {{192.168.1.1}}`

- EN (no matching Chinese example): Scan a set of TCP ports on a specific IP address:

`hping3 --scan {{80,3000,9000}} -S {{192.168.1.1}}`

- EN (no matching Chinese example): Perform a charge test on port 80:

`hping3 --flood -p {{80}} -S {{192.168.1.1}}`
