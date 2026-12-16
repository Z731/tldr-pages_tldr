# az storage account

## English introduction

> Manage storage accounts in Azure.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/storage/account>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create an storage account:

`az storage account create --name {{storage_account_name}} --resource-group {{azure_resource_group}} --location {{azure_location}} --sku {{storage_account_sku}}`

- EN (no matching Chinese example): Generate a shared access signature for a specific storage account:

`az storage account generate-sas --account-name {{storage_account_name}} --name {{account_name}} --permissions {{sas_permissions}} --expiry {{expiry_date}} --services {{storage_services}} --resource-types {{resource_types}}`

- EN (no matching Chinese example): List storage accounts:

`az storage account list --resource-group {{azure_resource_group}}`

- EN (no matching Chinese example): Delete a specific storage account:

`az storage account delete --name {{storage_account_name}} --resource-group {{azure_resource_group}}`
