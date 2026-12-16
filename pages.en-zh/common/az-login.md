# az login

## English introduction

> Log in to Azure.
> Part of `az`, the command-line client for Microsoft Azure.
> More information: <https://learn.microsoft.com/cli/azure/reference-index#az_login>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Log in interactively:

`az login`

- EN (no matching Chinese example): Log in with a service principal using a client secret:

`az login --service-principal --username {{https://azure-cli-service-principal}} --passsword {{secret}} --tenant {{someone.onmicrosoft.com}}`

- EN (no matching Chinese example): Log in with a service principal using a client certificate:

`az login --service-principal --username {{https://azure-cli-service-principal}} --password {{path/to/cert.pem}} --tenant {{someone.onmicrosoft.com}}`

- EN (no matching Chinese example): Log in using a VM's system assigned identity:

`az login --identity`

- EN (no matching Chinese example): Log in using a VM's user assigned identity:

`az login --identity --username /subscriptions/{{subscription_id}}/resourcegroups/{{my_rg}}/providers/Microsoft.ManagedIdentity/userAssignedIdentities/{{my_id}}`
