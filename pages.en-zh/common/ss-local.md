# ss-local

## English introduction

> Run a Shadowsocks client as a SOCKS5 proxy.
> More information: <https://github.com/shadowsocks/shadowsocks-libev/blob/master/doc/ss-local.asciidoc>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a Shadowsocks proxy by specifying the host, server port, local port, password, and encryption method:

`ss-local -s {{host}} -p {{server_port}} -l {{local port}} -k {{password}} -m {{encrypt_method}}`

- EN (no matching Chinese example): Run a Shadowsocks proxy by specifying the config file:

`ss-local -c {{path/to/config/file.json}}`

- EN (no matching Chinese example): Use a plugin to run the proxy client:

`ss-local --plugin {{plugin_name}} --plugin-opts {{plugin_options}}`

- EN (no matching Chinese example): Enable TCP fast open:

`ss-local --fast-open`
