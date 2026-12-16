# kustomize

## English introduction

> Kustomize is a tool to easily deploy resources for Kubernetes.
> More information: <https://github.com/kubernetes-sigs/kustomize>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create kustomization file with resources and namespace:

`kustomize create --resources {{deployment.yaml,service.yaml}} --namespace {{staging}}`

- EN (no matching Chinese example): Build kustomization file and deploy it with `kubectl`:

`kustomize build . | kubectl apply -f -`

- EN (no matching Chinese example): Set an image in the kustomization file:

`kustomize edit set image {{busybox=alpine:3.6}}`

- EN (no matching Chinese example): Search for Kubernetes resources in the current directory to be added to the kustomization file:

`kustomize create --autodetect`
