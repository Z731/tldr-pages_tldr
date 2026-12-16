# ngrok

## English introduction

> Reverse proxy that creates a secure tunnel from a public endpoint to a locally running web service.
> More information: <https://ngrok.com>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Expose a local HTTP service on a given port:

`ngrok http {{80}}`

- EN (no matching Chinese example): Expose a local HTTP service on a specific host:

`ngrok http {{foo.dev}}:{{80}}`

- EN (no matching Chinese example): Expose a local HTTPS server:

`ngrok http https://localhost`

- EN (no matching Chinese example): Expose TCP traffic on a given port:

`ngrok tcp {{22}}`

- EN (no matching Chinese example): Expose TLS traffic for a specific host and port:

`ngrok tls -hostname={{foo.com}} {{443}}`
