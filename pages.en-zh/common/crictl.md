# crictl

## English introduction

> Command-line for CRI-compatible container runtimes.
> More information: <https://github.com/kubernetes-sigs/cri-tools/blob/master/docs/crictl.md>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all kubernetes pods (Ready and NotReady):

`crictl pods`

- EN (no matching Chinese example): List all containers (Running and Exited):

`crictl ps --all`

- EN (no matching Chinese example): List all images:

`crictl images`

- EN (no matching Chinese example): Print information about specific containers:

`crictl inspect {{container_id1 container_id2 ...}}`

- EN (no matching Chinese example): Open a specific shell inside a running container:

`crictl exec -it {{container_id}} {{sh}}`

- EN (no matching Chinese example): Pull a specific image from a registry:

`crictl pull {{image:tag}}`

- EN (no matching Chinese example): Print and [f]ollow logs of a specific container:

`crictl logs -f {{container_id}}`

- EN (no matching Chinese example): Remove one or more images:

`crictl rmi {{image_id1 image_id2 ...}}`
