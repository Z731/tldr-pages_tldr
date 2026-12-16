# mkcert

## English introduction

> Tool for making locally-trusted development certificates.
> More information: <https://github.com/FiloSottile/mkcert>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install the local CA in the system trust store:

`mkcert -install`

- EN (no matching Chinese example): Generate certificate and private key for a given domain:

`mkcert {{example.org}}`

- EN (no matching Chinese example): Generate certificate and private key for multiple domains:

`mkcert {{example.org}} {{myapp.dev}} {{127.0.0.1}}`

- EN (no matching Chinese example): Generate wildcard certificate and private key for a given domain and its subdomains:

`mkcert "{{*.example.it}}"`

- EN (no matching Chinese example): Uninstall the local CA:

`mkcert -uninstall`
