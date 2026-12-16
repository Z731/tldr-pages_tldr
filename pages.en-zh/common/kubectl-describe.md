# kubectl describe

## English introduction

> Show details of Kubernetes objects and resources.
> More information: <https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#describe>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show details of pods in a namespace:

`kubectl describe pods -n {{namespace}}`

- EN (no matching Chinese example): Show details of nodes in a namespace:

`kubectl describe nodes -n {{namespace}}`

- EN (no matching Chinese example): Show the details of a specific pod in a namespace:

`kubectl describe pods {{pod_name}} -n {{namespace}}`

- EN (no matching Chinese example): Show the details of a specific node in a namespace:

`kubectl describe nodes {{node_name}} -n {{namespace}}`

- EN (no matching Chinese example): Show details of Kubernetes objects defined in a YAML manifest:

`kubectl describe -f {{path/to/manifest.yaml}}`
