# helm install

## English introduction

> Install a helm chart.
> More information: <https://helm.sh/docs/intro/using_helm/#helm-install-installing-a-package>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install a helm chart:

`helm install {{name}} {{repository_name}}/{{chart_name}}`

- EN (no matching Chinese example): Install a helm chart from an unpacked chart directory:

`helm install {{name}} {{path/to/source_directory}}`

- EN (no matching Chinese example): Install a helm chart from a URL:

`helm install {{package_name}} {{https://example.com/charts/packagename-1.2.3.tgz}}`

- EN (no matching Chinese example): Install a helm chart and generate a name:

`helm install {{repository_name}}/{{chart_name}} --generate-name`

- EN (no matching Chinese example): Perform a dry run:

`helm install {{name}} {{repository_name}}/{{chart_name}} --dry-run`

- EN (no matching Chinese example): Install a helm chart with custom values:

`helm install {{name}} {{repository_name}}/{{chart_name}} --set {{parameter1}}={{value1}},{{parameter2}}={{value2}}`

- EN (no matching Chinese example): Install a helm chart passing a custom values file:

`helm install {{name}} {{repository_name}}/{{chart_name}} --values {{path/to/values.yaml}}`
