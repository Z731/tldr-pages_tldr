# nettop

## English introduction

> Display updated information about the network.
> More information: <https://www.manpagez.com/man/1/nettop/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Monitor TCP and UDP sockets from all interfaces:

`nettop`

- EN (no matching Chinese example): Monitor TCP sockets from Loopback interfaces:

`nettop -m {{tcp}} -t {{loopback}}`

- EN (no matching Chinese example): Monitor a specific process:

`nettop -p "{{process_id|process_name}}"`

- EN (no matching Chinese example): Display a per-process summary:

`nettop -P`

- EN (no matching Chinese example): Print 10 samples of network information:

`nettop -l {{10}}`

- EN (no matching Chinese example): Monitor changes every 5 seconds:

`nettop -d -s {{5}}`

- EN (no matching Chinese example): While running nettop, list interactive commands:

`h`

- EN (no matching Chinese example): Display help:

`nettop -h`
