# cf

## English introduction

> Command-line tool to manage apps and services on Cloud Foundry.
> More information: <https://docs.cloudfoundry.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Log in to the Cloud Foundry API:

`cf login -a {{api_url}}`

- EN (no matching Chinese example): Push an app using the default settings:

`cf push {{app_name}}`

- EN (no matching Chinese example): View the services available from your organization:

`cf marketplace`

- EN (no matching Chinese example): Create a service instance:

`cf create-service {{service}} {{plan}} {{service_name}}`

- EN (no matching Chinese example): Connect an application to a service:

`cf bind-service {{app_name}} {{service_name}}`

- EN (no matching Chinese example): Run a script whose code is included in the app, but runs independently:

`cf run-task {{app_name}} "{{script_command}}" --name {{task_name}}`

- EN (no matching Chinese example): Start an interactive SSH session with a VM hosting an app:

`cf ssh {{app_name}}`

- EN (no matching Chinese example): View a dump of recent app logs:

`cf logs {{app_name}} --recent`
