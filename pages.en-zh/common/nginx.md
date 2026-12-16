# nginx

## English introduction

> Nginx web server.
> More information: <https://nginx.org/en/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start server with the default config file:

`nginx`

- EN (no matching Chinese example): Start server with a custom configuration file:

`nginx -c {{configuration_file}}`

- EN (no matching Chinese example): Start server with a prefix for all relative paths in the configuration file:

`nginx -c {{configuration_file}} -p {{prefix/for/relative/paths}}`

- EN (no matching Chinese example): Test the configuration without affecting the running server:

`nginx -t`

- EN (no matching Chinese example): Reload the configuration by sending a signal with no downtime:

`nginx -s reload`
