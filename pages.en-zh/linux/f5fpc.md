# f5fpc

## English introduction

> A proprietary commercial SSL VPN client by BIG-IP Edge.
> More information: <https://techdocs.f5.com/kb/en-us/products/big-ip_apm/manuals/product/apm-client-configuration-11-4-0/4.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open a new VPN connection:

`sudo f5fpc --start`

- EN (no matching Chinese example): Open a new VPN connection to a specific host:

`sudo f5fpc --start --host {{host.example.com}}`

- EN (no matching Chinese example): Specify a username (user will be prompted for a password):

`sudo f5fpc --start --host {{host.example.com}} --username {{user}}`

- EN (no matching Chinese example): Show the current VPN status:

`sudo f5fpc --info`

- EN (no matching Chinese example): Shutdown the VPN connection:

`sudo f5fpc --stop`
