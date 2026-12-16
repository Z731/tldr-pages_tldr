# aws configure

## English introduction

> Manage configuration for the AWS CLI.
> More information: <https://docs.aws.amazon.com/cli/latest/reference/configure/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Configure AWS CLI interactively (creates a new configuration or updates the default):

`aws configure`

- EN (no matching Chinese example): Configure a named profile for AWS CLI interactively (creates a new profile or updates an existing one):

`aws configure --profile {{profile_name}}`

- EN (no matching Chinese example): Display the value from a specific configuration variable:

`aws configure get {{name}}`

- EN (no matching Chinese example): Display the value for a configuration variable in a specific profile:

`aws configure get {{name}} --profile {{profile_name}}`

- EN (no matching Chinese example): Set the value of a specific configuration variable:

`aws configure set {{name}} {{value}}`

- EN (no matching Chinese example): Set the value of a configuration variable in a specific profile:

`aws configure set {{name}} {{value}} --profile {{profile_name}}`

- EN (no matching Chinese example): List the configuration entries:

`aws configure list`

- EN (no matching Chinese example): List the configuration entries for a specific profile:

`aws configure list --profile {{profile_name}}`
