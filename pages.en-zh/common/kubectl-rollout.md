# kubectl rollout

## English introduction

> Manage the rollout of a Kubernetes resource (deployments, daemonsets, and statefulsets).
> More information: <https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#rollout>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start a rolling restart of a resource:

`kubectl rollout restart {{resource_type}}/{{resource_name}}`

- EN (no matching Chinese example): Watch the rolling update status of a resource:

`kubectl rollout status {{resource_type}}/{{resource_name}}`

- EN (no matching Chinese example): Roll back a resource to the previous revision:

`kubectl rollout undo {{resource_type}}/{{resource_name}}`

- EN (no matching Chinese example): View the rollout history of a resource:

`kubectl rollout history {{resource_type}}/{{resource_name}}`
