# httping

## English introduction

> Measure the latency and throughput of a web server.
> More information: <https://manned.org/httping>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Ping the specified URL:

`httping -g {{url}}`

- EN (no matching Chinese example): Ping the web server on `host` and `port`:

`httping -h {{host}} -p {{port}}`

- EN (no matching Chinese example): Ping the web server on `host` using a TLS connection:

`httping -l -g https://{{host}}`

- EN (no matching Chinese example): Ping the web server on `host` using HTTP basic authentication:

`httping -g https://{{host}} -U {{username}} -P {{password}}`
