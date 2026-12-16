# testssl

## English introduction

> Check SSL/TLS protocols and ciphers supported by a server.
> More information: <https://testssl.sh/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Test a server (run every check) on port 443:

`testssl {{example.com}}`

- EN (no matching Chinese example): Test a different port:

`testssl {{example.com:465}}`

- EN (no matching Chinese example): Only check available protocols:

`testssl --protocols {{example.com}}`

- EN (no matching Chinese example): Only check vulnerabilities:

`testssl --vulnerable {{example.com}}`

- EN (no matching Chinese example): Only check HTTP security headers:

`testssl --headers {{example.com}}`
