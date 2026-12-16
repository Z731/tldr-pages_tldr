# az storage

## English introduction

> Manage Azure Cloud Storage resources.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/storage>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a storage account:

`az storage account create -g {{group_name}} -n {{account_name}} -l {{location}} --sku {{account_sku}}`

- EN (no matching Chinese example): List all storage accounts in a resource group:

`az storage account list -g {{group_name}}`

- EN (no matching Chinese example): List the access keys for a storage account:

`az storage account keys list -g {{group_name}} -n {{account_name}}`

- EN (no matching Chinese example): Delete a storage account:

`az storage account delete -g {{group_name}} -n {{account_name}}`

- EN (no matching Chinese example): Update the minimum tls version setting for a storage account:

`az storage account update --min-tls-version TLS1_2 -g {{group_name}} -n {{account_name}}`
