# cloudflared

## English introduction

> Command-line tool to create a persistent connection to the Cloudflare network.
> More information: <https://developers.cloudflare.com/argo-tunnel/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Authenticate and associate the connection to a domain in the Cloudflare account:

`cloudflared tunnel login`

- EN (no matching Chinese example): Establish a tunnel to a host in Cloudflare from the local server:

`cloudflared tunnel --hostname {{hostname}} localhost:{{port_number}}`

- EN (no matching Chinese example): Establish a tunnel to a host in Cloudflare from the local server, without verifying the local server's certificate:

`cloudflared tunnel --hostname {{hostname}} localhost:{{port_number}} --no-tls-verify`

- EN (no matching Chinese example): Save logs to a file:

`cloudflared tunnel --hostname {{hostname}} https://localhost:{{port_number}} --loglevel {{panic|fatal|error|warn|info|debug}} --logfile {{path/to/file}}`

- EN (no matching Chinese example): Install cloudflared as a system service:

`cloudflared service install`
