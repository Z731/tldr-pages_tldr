# aws lambda

## English introduction

> CLI for AWS lambda.
> More information: <https://docs.aws.amazon.com/cli/latest/reference/lambda/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a function:

`aws lambda invoke --function-name {{name}} {{path/to/response}}.json`

- EN (no matching Chinese example): Run a function with an input payload in JSON format:

`aws lambda invoke --function-name {{name}} --payload {{json}} {{path/to/response}}.json`

- EN (no matching Chinese example): List functions:

`aws lambda list-functions`

- EN (no matching Chinese example): Display the configuration of a function:

`aws lambda get-function-configuration --function-name {{name}}`

- EN (no matching Chinese example): List function aliases:

`aws lambda list-aliases --function-name {{name}}`

- EN (no matching Chinese example): Display the reserved concurrency configuration for a function:

`aws lambda get-function-concurrency --function-name {{name}}`

- EN (no matching Chinese example): List which AWS services can invoke the function:

`aws lambda get-policy --function-name {{name}}`
