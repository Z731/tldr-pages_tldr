# kubectl delete

## English introduction

> Delete Kubernetes resources.
> More information: <https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#delete>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Delete a specific pod:

`kubectl delete pod {{pod_name}}`

- EN (no matching Chinese example): Delete a specific deployment:

`kubectl delete deployment {{deployment_name}}`

- EN (no matching Chinese example): Delete a specific node:

`kubectl delete node {{node_name}}`

- EN (no matching Chinese example): Delete all pods in a specified namespace:

`kubectl delete pods --all --namespace {{namespace}}`

- EN (no matching Chinese example): Delete all deployments and services in a specified namespace:

`kubectl delete deployments,services --all --namespace {{namespace}}`

- EN (no matching Chinese example): Delete all nodes:

`kubectl delete nodes --all`

- EN (no matching Chinese example): Delete resources defined in a YAML manifest:

`kubectl delete --filename {{path/to/manifest.yaml}}`
