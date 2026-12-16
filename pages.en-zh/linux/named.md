# named

## English introduction

> Execute the DNS (Dynamic Name Service) server daemon that converts host names to IP addresses and vice versa.
> More information: <https://manned.org/named>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Read the default configuration file `/etc/named.conf`, read any initial data and listen for queries:

`named`

- EN (no matching Chinese example): Read a custom configuration file:

`named -c {{path/to/named.conf}}`

- EN (no matching Chinese example): Use IPv4 or IPv6 only, even if the host machine is capable of utilising other protocols:

`named {{-4|-6}}`

- EN (no matching Chinese example): Listen for queries on a specific port instead of the default port 53:

`named -p {{port}}`

- EN (no matching Chinese example): Run the server in the foreground and do not daemonize:

`named -f`
