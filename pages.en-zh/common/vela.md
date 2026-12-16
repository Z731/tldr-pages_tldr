# vela

## English introduction

> Command-line tools for the Vela pipeline.
> More information: <https://go-vela.github.io/docs/reference/cli/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Trigger a pipeline to run from a Git branch, commit or tag:

`vela add deployment --org {{organization}} --repo {{repository_name}} --target {{environment}} --ref {{branch|commit|refs/tags/git_tag}} --description "{{deploy_description}}"`

- EN (no matching Chinese example): List deployments for a repository:

`vela get deployment --org {{organization}} --repo {{repository_name}}`

- EN (no matching Chinese example): Inspect a specific deployment:

`vela view deployment --org {{organization}} --repo {{repository_name}} --deployment {{deployment_number}}`
