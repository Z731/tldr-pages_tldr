# stern

## English introduction

> Tail multiple pods and containers from Kubernetes.
> More information: <https://github.com/wercker/stern/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Tail all pods within a current namespace:

`stern .`

- EN (no matching Chinese example): Tail all pods with a specific status:

`stern . --container-state {{running|waiting|terminated}}`

- EN (no matching Chinese example): Tail all pods that matches a given regular expression:

`stern {{pod_query}}`

- EN (no matching Chinese example): Tail matched pods from all namespaces:

`stern {{pod_query}} --all-namespaces`

- EN (no matching Chinese example): Tail matched pods from 15 minutes ago:

`stern {{pod_query}} --since {{15m}}`

- EN (no matching Chinese example): Tail matched pods with a specific label:

`stern {{pod_query}} --selector {{release=canary}}`
