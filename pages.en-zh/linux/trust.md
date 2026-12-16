# trust

## English introduction

> Tool for operating on the trust policy store.
> More information: <https://manned.org/trust>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List trust policy store items:

`trust list`

- EN (no matching Chinese example): List information about specific items in the trust policy store:

`trust list --filter={{blocklist|ca-anchors|certificates|trust-policy}}`

- EN (no matching Chinese example): Store a specific trust anchor in the trust policy store:

`trust anchor {{path/to/certificate.crt}}`

- EN (no matching Chinese example): Remove a specific anchor from the trust policy store:

`trust anchor --remove {{path/to/certificate.crt}}`

- EN (no matching Chinese example): Extract trust policy from the shared trust policy store:

`trust extract --format=x509-directory --filter=ca-anchors {{path/to/directory}}`

- EN (no matching Chinese example): Display help for a subcommand:

`trust {{subcommand}} --help`
