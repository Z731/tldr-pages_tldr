# kubectl get

## English introduction

> Get Kubernetes objects and resources.
> More information: <https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#get>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Get all namespaces in the current cluster:

`kubectl get namespaces`

- EN (no matching Chinese example): Get nodes in a specified namespace:

`kubectl get nodes -n {{namespace}}`

- EN (no matching Chinese example): Get pods in a specified namespace:

`kubectl get pods -n {{namespace}}`

- EN (no matching Chinese example): Get deployments in a specified namespace:

`kubectl get deployments -n {{namespace}}`

- EN (no matching Chinese example): Get services in a specified namespace:

`kubectl get services -n {{namespace}}`

- EN (no matching Chinese example): Get all resources in a specified namespace:

`kubectl get all -n {{namespace}}`

- EN (no matching Chinese example): Get Kubernetes objects defined in a YAML manifest:

`kubectl get -f {{path/to/manifest.yaml}}`
