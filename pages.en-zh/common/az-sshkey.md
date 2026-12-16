# az sshkey

## English introduction

> Manage ssh public keys with virtual machines.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/sshkey>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new SSH key:

`az sshkey create --name {{name}} --resource-group {{resource_group}}`

- EN (no matching Chinese example): Upload an existing SSH key:

`az sshkey create --name {{name}} --resource-group {{resource_group}} --public-key "{{@path/to/key.pub}}"`

- EN (no matching Chinese example): List all SSH public keys:

`az sshkey list`

- EN (no matching Chinese example): Show information about an SSH public key:

`az sshkey show --name {{name}} --resource-group {{resource_group}}`
