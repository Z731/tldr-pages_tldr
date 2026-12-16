# kubeadm

## English introduction

> Command-line interface for creating and managing Kubernetes clusters.
> More information: <https://kubernetes.io/docs/reference/setup-tools/kubeadm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a Kubernetes master node:

`kubeadm init`

- EN (no matching Chinese example): Bootstrap a Kubernetes worker node and join it to a cluster:

`kubeadm join --token {{token}}`

- EN (no matching Chinese example): Create a new bootstrap token with a TTL of 12 hours:

`kubeadm token create --ttl {{12h0m0s}}`

- EN (no matching Chinese example): Check if the Kubernetes cluster is upgradeable and which versions are available:

`kubeadm upgrade plan`

- EN (no matching Chinese example): Upgrade Kubernetes cluster to a specified version:

`kubeadm upgrade apply {{version}}`

- EN (no matching Chinese example): View the kubeadm ConfigMap containing the cluster's configuration:

`kubeadm config view`

- EN (no matching Chinese example): Revert changes made to the host by 'kubeadm init' or 'kubeadm join':

`kubeadm reset`
