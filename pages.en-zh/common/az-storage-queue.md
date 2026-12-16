# az storage queue

## English introduction

> Manage storage queues in Azure.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/storage/queue>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a queue:

`az storage queue create --account-name {{storage_account_name}} --name {{queue_name}} --metadata {{queue_metadata}}`

- EN (no matching Chinese example): Generate a shared access signature for the queue:

`az storage queue generate-sas --account-name {{storage_account_name}} --name {{queue_name}} --permissions {{queue_permissions}} --expiry {{expiry_date}} --https-only`

- EN (no matching Chinese example): List queues in a storage account:

`az storage queue list --prefix {{filter_prefix}} --account-name {{storage_account_name}}`

- EN (no matching Chinese example): Delete the specified queue and any messages it contains:

`az storage queue delete --account-name {{storage_account_name}} --name {{queue_name}} --fail-not-exist`
