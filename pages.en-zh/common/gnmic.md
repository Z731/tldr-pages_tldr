# gnmic

## English introduction

> A gNMI command-line client.
> Manage gNMI network device configuration and view operational data.
> More information: <https://gnmic.kmrd.dev>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Request device capabilities:

`gnmic --address {{ip:port}} capabilities`

- EN (no matching Chinese example): Provide a username and password to fetch device capabilities:

`gnmic --address {{ip:port}} --username {{username}} --password {{password}} capabilities`

- EN (no matching Chinese example): Get a snapshot of the device state at a specific path:

`gnmic -a {{ip:port}} get --path {{path}}`

- EN (no matching Chinese example): Update device state at a specific path:

`gnmic -a {{ip:port}} set --update-path {{path}} --update-value {{value}}`

- EN (no matching Chinese example): Subscribe to target state updates under the subtree at a specific path:

`gnmic -a {{ip:port}} subscribe --path {{path}}`
