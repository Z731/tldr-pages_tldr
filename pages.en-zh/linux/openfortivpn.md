# openfortivpn

## English introduction

> A VPN client, for Fortinet's proprietary PPP+SSL VPN solution.
> More information: <https://github.com/adrienverge/openfortivpn>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to a VPN with a username and password:

`openfortivpn --username={{username}} --password={{password}}`

- EN (no matching Chinese example): Connect to a VPN using a specific configuration file (defaults to `/etc/openfortivpn/config`):

`sudo openfortivpn --config={{path/to/config}}`

- EN (no matching Chinese example): Connect to a VPN by specifying the host and port:

`openfortivpn {{host}}:{{port}}`

- EN (no matching Chinese example): Trust a given gateway by passing in its certificate's sha256 sum:

`openfortivpn --trusted-cert={{sha256_sum}}`
