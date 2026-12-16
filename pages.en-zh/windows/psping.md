# psping

## English introduction

> A ping tool that includes TCP ping, latency and bandwidth measurement.
> More information: <https://learn.microsoft.com/sysinternals/downloads/psping>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Ping a host using ICMP:

`psping {{hostname}}`

- EN (no matching Chinese example): Ping a host over a TCP port:

`psping {{hostname}}:{{port}}`

- EN (no matching Chinese example): Specify the number of pings and perform it quietly:

`psping {{hostname}} -n {{pings}} -q`

- EN (no matching Chinese example): Ping the target over TCP 50 times and produce a histogram of the results:

`psping {{hostname}}:{{port}} -q -n {{50}} -h`

- EN (no matching Chinese example): Display usage information:

`psping /?`
