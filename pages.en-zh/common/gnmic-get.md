# gnmic get

## English introduction

> Get a snapshot of a gnmi network device operation data.
> More information: <https://gnmic.kmrd.dev/cmd/get>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Get a snapshot of the device state at a specific path:

`gnmic --address {{ip:port}} get --path {{path}}`

- EN (no matching Chinese example): Query the device state at multiple paths:

`gnmic -a {{ip:port}} get --path {{path1}} --path {{path2}}`

- EN (no matching Chinese example): Query the device state at multiple paths with a common prefix:

`gnmic -a {{ip:port}} get --prefix {{prefix}} --path {{path1}} --path {{path2}}`

- EN (no matching Chinese example): Query the device state and specify reponse encoding (json_ietf):

`gnmic -a {{ip:port}} get --path {{path}} --encoding json_ietf`
