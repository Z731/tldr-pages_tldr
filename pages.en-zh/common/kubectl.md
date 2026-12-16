# kubectl

## English introduction

> Command-line interface for running commands against Kubernetes clusters.
> Some subcommands such as `kubectl run` have their own usage documentation.
> More information: <https://kubernetes.io/docs/reference/kubectl/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List information about a resource with more details:

`kubectl get {{pod|service|deployment|ingress|...}} -o wide`

- EN (no matching Chinese example): Update specified pod with the label 'unhealthy' and the value 'true':

`kubectl label pods {{name}} unhealthy=true`

- EN (no matching Chinese example): List all resources with different types:

`kubectl get all`

- EN (no matching Chinese example): Display resource (CPU/Memory/Storage) usage of nodes or pods:

`kubectl top {{pod|node}}`

- EN (no matching Chinese example): Print the address of the master and cluster services:

`kubectl cluster-info`

- EN (no matching Chinese example): Display an explanation of a specific field:

`kubectl explain {{pods.spec.containers}}`

- EN (no matching Chinese example): Print the logs for a container in a pod or specified resource:

`kubectl logs {{pod_name}}`

- EN (no matching Chinese example): Run command in an existing pod:

`kubectl exec {{pod_name}} -- {{ls /}}`
