# kind

## English introduction

> Tool for running local Kubernetes clusters using Docker container "nodes".
> Designed for testing Kubernetes itself, but may be used for local development or continuous integration.
> More information: <https://github.com/kubernetes-sigs/kind>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a local Kubernetes cluster:

`kind create cluster --name {{cluster_name}}`

- EN (no matching Chinese example): Delete one or more clusters:

`kind delete clusters {{cluster_name}}`

- EN (no matching Chinese example): Get details about clusters, nodes, or the kubeconfig:

`kind get {{clusters|nodes|kubeconfig}}`

- EN (no matching Chinese example): Export the kubeconfig or the logs:

`kind export {{kubeconfig|logs}}`
