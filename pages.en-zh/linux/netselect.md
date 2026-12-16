# netselect

## English introduction

> Speed test for choosing a fast network server.
> More information: <https://github.com/apenwarr/netselect>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Choose the server with the lowest latency:

`sudo netselect {{host_1}} {{host_2}}`

- EN (no matching Chinese example): Display nameserver resolution and statistics:

`sudo netselect -vv {{host_1}} {{host_2}}`

- EN (no matching Chinese example): Define maximum TTL (time to live):

`sudo netselect -m {{10}} {{host_1}} {{host_2}}`

- EN (no matching Chinese example): Print fastest N servers among the hosts:

`sudo netselect -s {{N}} {{host_1}} {{host_2}} {{host_3}}`

- EN (no matching Chinese example): List available options:

`netselect`
