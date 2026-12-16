# chisel

## English introduction

> Create TCP tunnels. Includes both client and server.
> More information: <https://github.com/jpillora/chisel>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a Chisel server:

`chisel server`

- EN (no matching Chinese example): Run a Chisel server listening to a specific port:

`chisel server -p {{server_port}}`

- EN (no matching Chinese example): Run a chisel server that accepts authenticated connections using username and password:

`chisel server --auth {{username}}:{{password}}`

- EN (no matching Chinese example): Connect to a Chisel server and tunnel a specific port to a remote server and port:

`chisel client {{server_ip}}:{{server_port}} {{local_port}}:{{remote_server}}:{{remote_port}}`

- EN (no matching Chinese example): Connect to a Chisel server and tunnel a specific host and port to a remote server and port:

`chisel client {{server_ip}}:{{server_port}} {{local_host}}:{{local_port}}:{{remote_server}}:{{remote_port}}`

- EN (no matching Chinese example): Connect to a Chisel server using username and password authentication:

`chisel client --auth {{username}}:{{password}} {{server_ip}}:{{server_port}} {{local_port}}:{{remote_server}}:{{remote_port}}`
