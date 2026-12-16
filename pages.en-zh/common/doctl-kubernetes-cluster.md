# doctl kubernetes cluster

## English introduction

> Manage Kubernetes clusters and view configuration options relating to clusters.
> More information: <https://docs.digitalocean.com/reference/doctl/reference/kubernetes/cluster/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a Kubernetes cluster:

`doctl kubernetes cluster create --count {{3}} --region {{nyc1}} --size {{s-1vcpu-2gb}} --version {{latest}} {{cluster_name}}`

- EN (no matching Chinese example): List all Kubernetes clusters:

`doctl kubernetes cluster list`

- EN (no matching Chinese example): Fetch and save the kubeconfig:

`doctl kubernetes cluster kubeconfig save {{cluster_name}}`

- EN (no matching Chinese example): Check for available upgrades:

`doctl kubernetes cluster get-upgrades {{cluster_name}}`

- EN (no matching Chinese example): Upgrade a cluster to a new Kubernetes version:

`doctl kubernetes cluster upgrade {{cluster_name}}`

- EN (no matching Chinese example): Delete a cluster:

`doctl kubernetes cluster delete {{cluster_name}}`
