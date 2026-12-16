# az storage container

## English introduction

> Manage blob storage containers in Azure.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/storage/container>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a container in a storage account:

`az storage container create --account-name {{storage_account_name}} --name {{container_name}} --public-access {{access_level}} --fail-on-exist`

- EN (no matching Chinese example): Generate a shared access signature for the container:

`az storage container generate-sas --account-name {{storage_account_name}} --name {{container_name}} --permissions {{sas_permissions}} --expiry {{expiry_date}} --https-only`

- EN (no matching Chinese example): List containers in a storage account:

`az storage container list --account-name {{storage_account_name}} --prefix {{filter_prefix}}`

- EN (no matching Chinese example): Mark the specified container for deletion:

`az storage container delete --account-name {{storage_account_name}} --name {{container_name}} --fail-not-exist`
