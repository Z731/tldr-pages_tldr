# aws

## English introduction

> The official CLI tool for Amazon Web Services.
> Some subcommands such as `aws s3` have their own usage documentation.
> More information: <https://aws.amazon.com/cli>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Configure the AWS Command-line:

`aws configure wizard`

- EN (no matching Chinese example): Configure the AWS Command-line using SSO:

`aws configure sso`

- EN (no matching Chinese example): See help text for the AWS command:

`aws {{command}} help`

- EN (no matching Chinese example): Get the caller identity (used to troubleshoot permissions):

`aws sts get-caller-identity`

- EN (no matching Chinese example): List AWS resources in a region and output in YAML:

`aws dynamodb list-tables --region {{us-east-1}} --output yaml`

- EN (no matching Chinese example): Use auto prompt to help with a command:

`aws iam create-user --cli-auto-prompt`

- EN (no matching Chinese example): Get an interactive wizard for an AWS resource:

`aws dynamodb wizard {{new_table}}`

- EN (no matching Chinese example): Generate a JSON CLI Skeleton (useful for infrastructure as code):

`aws dynamodb update-table --generate-cli-skeleton`
