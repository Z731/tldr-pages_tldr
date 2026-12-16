# kops

## English introduction

> Create, destroy, upgrade and maintain Kubernetes clusters from the command-line.
> More information: <https://github.com/kubernetes/kops/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a cluster from the configuration specification:

`kops create cluster -f {{cluster_name.yaml}}`

- EN (no matching Chinese example): Create a new ssh public key:

`kops create secret sshpublickey {{key_name}} -i {{~/.ssh/id_rsa.pub}}`

- EN (no matching Chinese example): Export the cluster configuration to the `~/.kube/config` file:

`kops export kubecfg {{cluster_name}}`

- EN (no matching Chinese example): Get the cluster configuration as YAML:

`kops get cluster {{cluster_name}} -o yaml`

- EN (no matching Chinese example): Delete a cluster:

`kops delete cluster {{cluster_name}} --yes`
