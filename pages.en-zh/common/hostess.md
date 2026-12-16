# hostess

## English introduction

> An idempotent command-line utility for managing the `/etc/hosts` file.
> More information: <https://github.com/cbednarski/hostess>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List domains, target IP addresses and on/off status:

`hostess list`

- EN (no matching Chinese example): Add a domain pointing to your machine to your hosts file:

`hostess add {{local.example.com}} {{127.0.0.1}}`

- EN (no matching Chinese example): Remove a domain from your hosts file:

`hostess del {{local.example.com}}`

- EN (no matching Chinese example): Disable a domain (but don't remove it):

`hostess off {{local.example.com}}`
