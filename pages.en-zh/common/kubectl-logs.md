# kubectl logs

## English introduction

> Show logs for containers in a pod.
> More information: <https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#logs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show logs for a single-container pod:

`kubectl logs {{pod_name}}`

- EN (no matching Chinese example): Show logs for a specified container in a pod:

`kubectl logs --container {{container_name}} {{pod_name}}`

- EN (no matching Chinese example): Show logs for all containers in a pod:

`kubectl logs --all-containers={{true}} {{pod_name}}`

- EN (no matching Chinese example): Stream pod logs:

`kubectl logs --follow {{pod_name}}`

- EN (no matching Chinese example): Stream logs for a specified container in a pod:

`kubectl logs --follow --container {{container_name}} {{pod_name}}`

- EN (no matching Chinese example): Show pod logs newer than a relative time like `10s`, `5m`, or `1h`:

`kubectl logs --since={{relative_time}} {{pod_name}}`

- EN (no matching Chinese example): Show the 10 most recent logs in a pod:

`kubectl logs --tail={{10}} {{pod_name}}`
