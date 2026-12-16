# az network

## English introduction

> Manage Azure Network resources.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/network>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List network resources in a region that are used against a subscription quota:

`az network list-usages`

- EN (no matching Chinese example): List all virtual networks in a subscription:

`az network vnet list`

- EN (no matching Chinese example): Create a virtual network:

`az network vnet create --address-prefixes {{10.0.0.0/16}} --name {{vnet}} --resource_group {{group_name}} --submet-name {{subnet}} --subnet-prefixes {{10.0.0.0/24}}`

- EN (no matching Chinese example): Enable accelerated networking for a network interface card:

`az network nic update --accelerated-networking true --name {{nic}} --resource-group {{resource_group}}`
