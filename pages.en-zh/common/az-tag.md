# az tag

## English introduction

> Manage tags on a resource.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/tag>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a tag value:

`az tag add-value --name {{tag_name}} --value {{tag_value}}`

- EN (no matching Chinese example): Create a tag in the subscription:

`az tag create --name {{tag_name}}`

- EN (no matching Chinese example): Delete a tag from the subscription:

`az tag delete --name {{tag_name}}`

- EN (no matching Chinese example): List all tags on a subscription:

`az tag list --resource-id /subscriptions/{{subscription_id}}`

- EN (no matching Chinese example): Delete a tag value for a specific tag name:

`az tag remove-value --name {{tag_name}} --value {{tag_value}}`
