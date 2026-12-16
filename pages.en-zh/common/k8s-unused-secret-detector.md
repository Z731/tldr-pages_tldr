# k8s-unused-secret-detector

## English introduction

> Command-line interface tool for detecting unused Kubernetes secrets.
> More information: <https://github.com/dtan4/k8s-unused-secret-detector>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Detect unused secrets:

`k8s-unused-secret-detector`

- EN (no matching Chinese example): Detect unused secrets in a specific namespace:

`k8s-unused-secret-detector -n {{namespace}}`

- EN (no matching Chinese example): Delete unused secrets in a specific namespace:

`k8s-unused-secret-detector -n {{namespace}} | kubectl delete secret -n {{namespace}}`
