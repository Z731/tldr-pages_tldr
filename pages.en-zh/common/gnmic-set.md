# gnmic set

## English introduction

> Modify gnmi network device configuration.
> More information: <https://gnmic.kmrd.dev/cmd/set>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update the value of a path:

`gnmic --address {{ip:port}} set --update-path {{path}} --update-value {{value}}`

- EN (no matching Chinese example): Update the value of a path to match the contents of a json file:

`gnmic -a {{ip:port}} set --update-path {{path}} --update-file {{filepath}}`

- EN (no matching Chinese example): Replace the value of a path to match the contents of a json file:

`gnmic -a {{ip:port}} set --replace-path {{path}} --replace-file {{filepath}}`

- EN (no matching Chinese example): Delete the node at a given path:

`gnmic -a {{ip:port}} set --delete {{path}}`
