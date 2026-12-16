# aws cognito-idp

## English introduction

> Manage Amazon Cognito user pool and its users and groups using the CLI.
> More information: <https://awscli.amazonaws.com/v2/documentation/api/latest/reference/cognito-idp/index.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new Cognito user pool:

`aws cognito-idp create-user-pool --pool-name {{name}}`

- EN (no matching Chinese example): List all user pools:

`aws cognito-idp list-user-pools --max-results {{10}}`

- EN (no matching Chinese example): Delete a specific user pool:

`aws cognito-idp delete-user-pool --user-pool-id {{user_pool_id}}`

- EN (no matching Chinese example): Create a user in a specific pool:

`aws cognito-idp admin-create-user --username {{username}} --user-pool-id {{user_pool_id}}`

- EN (no matching Chinese example): List the users of a specific pool:

`aws cognito-idp list-users --user-pool-id {{user_pool_id}}`

- EN (no matching Chinese example): Delete a user from a specific pool:

`aws cognito-idp admin-delete-user --username {{username}} --user-pool-id {{user_pool_id}}`
