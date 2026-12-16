# helm

## English introduction

> Helm is a package manager for Kubernetes.
> Some subcommands such as `helm install` have their own usage documentation.
> More information: <https://helm.sh/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a helm chart:

`helm create {{chart_name}}`

- EN (no matching Chinese example): Add a new helm repository:

`helm repo add {{repository_name}}`

- EN (no matching Chinese example): List helm repositories:

`helm repo list`

- EN (no matching Chinese example): Update helm repositories:

`helm repo update`

- EN (no matching Chinese example): Delete a helm repository:

`helm repo remove {{repository_name}}`

- EN (no matching Chinese example): Install a helm chart:

`helm install {{name}} {{repository_name}}/{{chart_name}}`

- EN (no matching Chinese example): Download helm chart as a tar archive:

`helm get {{chart_release_name}}`

- EN (no matching Chinese example): Update helm dependencies:

`helm dependency update`
