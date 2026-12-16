# aws quicksight

## English introduction

> CLI for AWS QuickSight.
> Access QuickSight entities.
> More information: <https://docs.aws.amazon.com/cli/latest/reference/quicksight/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List datasets:

`aws quicksight list-data-sets --aws-account-id {{aws_account_id}}`

- EN (no matching Chinese example): List users:

`aws quicksight list-users --aws-account-id {{aws_account_id}} --namespace default`

- EN (no matching Chinese example): List groups:

`aws quicksight list-groups --aws-account-id {{aws_account_id}} --namespace default`

- EN (no matching Chinese example): List dashboards:

`aws quicksight list-dashboards --aws-account-id {{aws_account_id}}`

- EN (no matching Chinese example): Display detailed information about a dataset:

`aws quicksight describe-data-set --aws-account-id {{aws_account_id}} --data-set-id {{data_set_id}}`

- EN (no matching Chinese example): Display who has access to the dataset and what kind of actions they can perform on the dataset:

`aws quicksight describe-data-set-permissions --aws-account-id {{aws_account_id}} --data-set-id {{data_set_id}}`
