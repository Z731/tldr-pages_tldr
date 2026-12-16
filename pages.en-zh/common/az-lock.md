# az lock

## English introduction

> Manage Azure locks.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/lock>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a read-only subscription level lock:

`az lock create --name {{lock_name}} --lock-type ReadOnly`

- EN (no matching Chinese example): Create a read-only resource group level lock:

`az lock create --name {{lock_name}} --resource-group {{group_name}} --lock-type ReadOnly`

- EN (no matching Chinese example): Delete a subscription level lock:

`az lock delete --name {{lock_name}}`

- EN (no matching Chinese example): Delete a resource group level lock:

`az lock delete --name {{lock_name}} --resource-group {{group_name}}`

- EN (no matching Chinese example): List out all locks on the subscription level:

`az lock list`

- EN (no matching Chinese example): Show a subscription level lock:

`az lock show -n {{lock_name}}`
