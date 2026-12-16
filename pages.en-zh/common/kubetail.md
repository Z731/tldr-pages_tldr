# kubetail

## English introduction

> Utility to tail multiple Kubernetes pod logs at the same time.
> More information: <https://github.com/johanhaleby/kubetail>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Tail the logs of multiple pods (whose name starts with "my_app") in one go:

`kubetail {{my_app}}`

- EN (no matching Chinese example): Tail only a specific container from multiple pods:

`kubetail {{my_app}} -c {{my_container}}`

- EN (no matching Chinese example): To tail multiple containers from multiple pods:

`kubetail {{my_app}} -c {{my_container_1}} -c {{my_container_2}}`

- EN (no matching Chinese example): To tail multiple applications at the same time separate them by comma:

`kubetail {{my_app_1}},{{my_app_2}}`
