# az provider

## English introduction

> Manage resource providers.
> Part of `azure-cli`.
> More information: <https://docs.microsoft.com/cli/azure/provider>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Register a provider:

`az provider register --namespace {{Microsoft.PolicyInsights}}`

- EN (no matching Chinese example): Unregister a provider:

`az provider unregister --namespace {{Microsoft.Automation}}`

- EN (no matching Chinese example): List all providers for a subscription:

`az provider list`

- EN (no matching Chinese example): Show information about a specific provider:

`az provider show --namespace {{Microsoft.Storage}}`

- EN (no matching Chinese example): List all resource types for a specific provider:

`az provider list --query "[?namespace=='{{Microsoft.Network}}'].resourceTypes[].resourceType"`
