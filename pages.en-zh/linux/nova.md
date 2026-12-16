# nova

## English introduction

> The OpenStack project that provides a way to provision compute instances.
> More information: <https://docs.openstack.org/nova/latest/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List VMs on current tenant:

`nova list`

- EN (no matching Chinese example): List VMs of all tenants (admin user only):

`nova list --all-tenants`

- EN (no matching Chinese example): Boot a VM on a specific host:

`nova boot --nic net-id={{net_id}} --image {{image_id}} --flavor {{flavor}} --availability-zone nova:{{host_name}} {{vm_name}}`

- EN (no matching Chinese example): Start a server:

`nova start {{server}}`

- EN (no matching Chinese example): Stop a server:

`nova stop {{server}}`

- EN (no matching Chinese example): Attach a network interface to a specific VM:

`nova interface-attach --net-id {{net_id}} {{server}}`
