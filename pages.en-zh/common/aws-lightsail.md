# aws lightsail

## English introduction

> Manage Amazon Lightsail resources using the CLI.
> More information: <https://awscli.amazonaws.com/v2/documentation/api/latest/reference/lightsail/index.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all virtual private servers, or instances:

`aws lightsail get-instances`

- EN (no matching Chinese example): List all bundles (instance plans):

`aws lightsail list-bundles`

- EN (no matching Chinese example): List all available instance images, or blueprints:

`aws lightsail list-blueprints`

- EN (no matching Chinese example): Create an instance:

`aws lightsail create-instances --instance-names {{name}} --availability-zone {{region}} --bundle-id {{nano_2_0}} --blueprint-id {{blueprint_id}}`

- EN (no matching Chinese example): Print the state of a specific instance:

`aws lightsail get-instance-state --instance-name {{name}}`

- EN (no matching Chinese example): Stop a specific instance:

`aws lightsail stop-instance --instance-name {{name}}`

- EN (no matching Chinese example): Delete a specific instance:

`aws lightsail delete-instance --instance-name {{name}}`
