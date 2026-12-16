# dnstracer

## English introduction

> The dnstracer command determines where a DNS gets its information from.
> More information: <https://manned.org/dnstracer>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Find out where your local DNS got the information on www.example.com:

`dnstracer {{www.example.com}}`

- EN (no matching Chinese example): Start with a [s]pecific DNS that you already know:

`dnstracer -s {{dns.example.org}} {{www.example.com}}`

- EN (no matching Chinese example): Only query IPv4 servers:

`dnstracer -4 {{www.example.com}}`

- EN (no matching Chinese example): Retry each request 5 times on failure:

`dnstracer -r {{5}} {{www.example.com}}`

- EN (no matching Chinese example): Display all steps during execution:

`dnstracer -v {{www.example.com}}`

- EN (no matching Chinese example): Display an [o]verview of all received answers after execution:

`dnstracer -o {{www.example.com}}`
