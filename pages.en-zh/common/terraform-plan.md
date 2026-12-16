# terraform plan

## English introduction

> Generate and show Terraform execution plans.
> More information: <https://www.terraform.io/docs/cli/commands/plan.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate and show the execution plan in the currently directory:

`terraform plan`

- EN (no matching Chinese example): Show a plan to destroy all remote objects that currently exist:

`terraform plan -destroy`

- EN (no matching Chinese example): Show a plan to update the Terraform state and output values:

`terraform plan -refresh-only`

- EN (no matching Chinese example): Specify values for input variables:

`terraform plan -var '{{name1}}={{value1}}' -var '{{name2}}={{value2}}'`

- EN (no matching Chinese example): Focus Terraform's attention on only a subset of resources:

`terraform plan -target {{resource_type.resource_name[instance index]}}`

- EN (no matching Chinese example): Output a plan as JSON:

`terraform plan -json`

- EN (no matching Chinese example): Write a plan to a specific file:

`terraform plan -no-color > {{path/to/file}}`
