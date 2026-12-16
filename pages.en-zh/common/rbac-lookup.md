# rbac-lookup

## English introduction

> Find roles and cluster roles attached to any user, service account or group name in your Kubernetes cluster.
> More information: <https://github.com/reactiveops/rbac-lookup>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): View all RBAC bindings:

`rbac-lookup`

- EN (no matching Chinese example): View RBAC bindings that match a given expression:

`rbac-lookup {{search_term}}`

- EN (no matching Chinese example): View all RBAC bindings along with the source role binding:

`rbac-lookup -o wide`

- EN (no matching Chinese example): View all RBAC bindings filtered by subject:

`rbac-lookup -k {{user|group|serviceaccount}}`

- EN (no matching Chinese example): View all RBAC bindings along with IAM roles (if you are using GKE):

`rbac-lookup --gke`
