# caddy

## English introduction

> An enterprise-ready open source web server with automatic HTTPS, written in Go.
> More information: <https://caddyserver.com>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start Caddy in the foreground:

`caddy run`

- EN (no matching Chinese example): Start Caddy with the specified Caddyfile:

`caddy run --config {{path/to/Caddyfile}}`

- EN (no matching Chinese example): Start Caddy in the background:

`caddy start`

- EN (no matching Chinese example): Stop a background Caddy process:

`caddy stop`

- EN (no matching Chinese example): Run a simple file server on the specified port with a browsable interface:

`caddy file-server --listen :{{8000}} --browse`

- EN (no matching Chinese example): Run a reverse proxy server:

`caddy reverse-proxy --from :{{80}} --to localhost:{{8000}}`
