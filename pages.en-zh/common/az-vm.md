# az vm

## English introduction

> Manage virtual machines in Azure.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/vm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List details of available Virtual Machines:

`az vm list`

- EN (no matching Chinese example): Create a virtual machine using the default Ubuntu image and generate ssh keys:

`az vm create --resource-group {{rg}} --name {{vm_name}} --image {{UbuntuLTS}} --admin-user {{azureuser}} --generate-ssh-keys`

- EN (no matching Chinese example): Stop a Virtual Machine:

`az vm stop --resource-group {{rg}} --name {{vm_name}}`

- EN (no matching Chinese example): Deallocate a Virtual Machine:

`az vm deallocate --resource-group {{rg}} --name {{vm_name}}`

- EN (no matching Chinese example): Start a Virtual Machine:

`az vm start --resource-group {{rg}} --name {{vm_name}}`

- EN (no matching Chinese example): Restart a Virtual Machine:

`az vm restart --resource-group {{rg}} --name {{vm_name}}`

- EN (no matching Chinese example): List VM images available in the Azure Marketplace:

`az vm image list`
