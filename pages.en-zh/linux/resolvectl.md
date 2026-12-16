# resolvectl

## English introduction

> Resolve domain names, IPV4 and IPv6 addresses, DNS resource records, and services.
> Introspect and reconfigure the DNS resolver.
> More information: <https://www.freedesktop.org/software/systemd/man/resolvectl.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show DNS settings:

`resolvectl status`

- EN (no matching Chinese example): Resolve the IPv4 and IPv6 addresses for one or more domains:

`resolvectl query {{domain1 domain2 ...}}`

- EN (no matching Chinese example): Retrieve the domain of a specified IP:

`resolvectl query {{ip_address}}`

- EN (no matching Chinese example): Retrieve an MX record of domain:

`resolvectl --legend={{no}} --type={{MX}} query {{domain}}`

- EN (no matching Chinese example): Resolve an SRV record, for example _xmpp-server._tcp gmail.com:

`resolvectl service _{{service}}._{{protocol}} {{name}}`

- EN (no matching Chinese example): Retrieve the public key from an email address from an OPENPGPKEY DNS record:

`resolvectl opengpg {{email}}`

- EN (no matching Chinese example): Retrieve a TLS key:

`resolvectl tlsa tcp {{domain}}:443`
