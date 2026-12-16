# tailscale up

## English introduction

> Connects the client to the Tailscale network.
> In version 1.8 and above, command line arguments are stored and reused until they're overwritten or `--reset` is called.
> More information: <https://tailscale.com/kb/admin/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to Tailscale:

`sudo tailscale up`

- EN (no matching Chinese example): Connect and offer the current machine to be an exit node for internet traffic:

`sudo tailscale up --advertise-exit-node`

- EN (no matching Chinese example): Connect using a specific node for internet traffic:

`sudo tailscale up --exit-node={{exit_node_ip}}`

- EN (no matching Chinese example): Connect and block incoming connections to the current node:

`sudo tailscale up --shields-up`

- EN (no matching Chinese example): Connect and don't accept DNS configuration from the admin panel (defaults to `true`):

`sudo tailscale up --accept-dns={{false}}`

- EN (no matching Chinese example): Connect and configure Tailscale as a subnet router:

`sudo tailscale up --advertise-routes={{10.0.0.0/24}},{{10.0.1.0/24}}`

- EN (no matching Chinese example): Connect and accept subnet routes from Tailscale:

`sudo tailscale up --accept-routes`

- EN (no matching Chinese example): Reset unspecified settings to their default values and connect:

`sudo tailscale up --reset`
