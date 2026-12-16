# aws-vault

## English introduction

> A vault for securely storing and accessing AWS credentials in development environments.
> More information: <https://github.com/99designs/aws-vault>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add credentials to the secure keystore:

`aws-vault add {{profile}}`

- EN (no matching Chinese example): Execute a command with AWS credentials in the environment:

`aws-vault exec {{profile}} -- {{aws s3 ls}}`

- EN (no matching Chinese example): Open a browser window and login to the AWS Console:

`aws-vault login {{profile}}`

- EN (no matching Chinese example): List profiles, along with their credentials and sessions:

`aws-vault list`

- EN (no matching Chinese example): Rotate AWS credentials:

`aws-vault rotate {{profile}}`

- EN (no matching Chinese example): Remove credentials from the secure keystore:

`aws-vault remove {{profile}}`
