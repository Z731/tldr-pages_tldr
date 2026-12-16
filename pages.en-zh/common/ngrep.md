# ngrep

## English introduction

> Filter network traffic packets using regular expressions.
> More information: <https://github.com/jpr5/ngrep>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Capture traffic of all interfaces:

`ngrep -d any`

- EN (no matching Chinese example): Capture traffic of a specific interface:

`ngrep -d {{eth0}}`

- EN (no matching Chinese example): Capture traffic crossing port 22 of interface eth0:

`ngrep -d {{eth0}} port {{22}}`

- EN (no matching Chinese example): Capture traffic from or to a host:

`ngrep host {{www.example.com}}`

- EN (no matching Chinese example): Filter keyword 'User-Agent:' of interface eth0:

`ngrep -d {{eth0}} '{{User-Agent:}}'`
