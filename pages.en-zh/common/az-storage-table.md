# az storage table

## English introduction

> Manage NoSQL key-value storage in Azure.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/storage/table>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new table in the storage account:

`az storage table create --account-name {{storage_account_name}} --name {{table_name}} --fail-on-exist`

- EN (no matching Chinese example): Generate a shared access signature for the table:

`az storage table generate-sas --account-name {{storage_account_name}} --name {{table_name}} --permissions {{sas_permissions}} --expiry {{expiry_date}} --https-only`

- EN (no matching Chinese example): List tables in a storage account:

`az storage table list --account-name {{storage_account_name}}`

- EN (no matching Chinese example): Delete the specified table and any data it contains:

`az storage table delete --account-name {{storage_account_name}} --name {{table_name}} --fail-not-exist`
