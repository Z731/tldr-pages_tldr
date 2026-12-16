# azcopy

## English introduction

> A file transfer tool for uploading to Azure Cloud Storage Accounts.
> More information: <https://learn.microsoft.com/azure/storage/common/storage-use-azcopy-v10>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Log in to an Azure Tenant:

`azopy login`

- EN (no matching Chinese example): Upload a local file:

`azcopy copy '{{path/to/source/file}}' 'https://{{storage_account_name}}.blob.core.windows.net/{{container_name}}/{{blob_name}}'`

- EN (no matching Chinese example): Upload files with `.txt` and `.jpg` extensions:

`azcopy copy '{{path/to/source}}' 'https://{{storage_account_name}}.blob.core.windows.net/{{container_name}}' --include-pattern '{{*.txt;*.jpg}}'`

- EN (no matching Chinese example): Copy a container directly between two Azure storage accounts:

`azcopy copy 'https://{{source_storage_account_name}}.blob.core.windows.net/{{container_name}}' 'https://{{destination_storage_account_name}}.blob.core.windows.net/{{container_name}}'`

- EN (no matching Chinese example): Synchronize a local directory and delete files in the destination if they no longer exist in the source:

`azcopy sync '{{path/to/source}}' 'https://{{storage_account_name}}.blob.core.windows.net/{{container_name}}' --recursive --delete-destination=true`

- EN (no matching Chinese example): Display detailed usage information:

`azcopy --help`
