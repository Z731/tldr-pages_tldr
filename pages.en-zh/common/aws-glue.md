# aws glue

## English introduction

> CLI for AWS Glue.
> Defines the public endpoint for the AWS Glue service.
> More information: <https://docs.aws.amazon.com/cli/latest/reference/glue/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List jobs:

`aws glue list-jobs`

- EN (no matching Chinese example): Start a job:

`aws glue start-job-run --job-name {{job_name}}`

- EN (no matching Chinese example): Start running a workflow:

`aws glue start-workflow-run --name {{workflow_name}}`

- EN (no matching Chinese example): List triggers:

`aws glue list-triggers`

- EN (no matching Chinese example): Start a trigger:

`aws glue start-trigger --name {{trigger_name}}`

- EN (no matching Chinese example): Create a dev endpoint:

`aws glue create-dev-endpoint --endpoint-name {{name}} --role-arn {{role_arn_used_by_endpoint}}`
