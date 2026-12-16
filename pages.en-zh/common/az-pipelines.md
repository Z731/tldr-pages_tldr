# az pipelines

## English introduction

> Manage Azure Pipelines resources.
> Part of `azure-cli`.
> More information: <https://learn.microsoft.com/cli/azure/pipelines>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new Azure Pipeline (YAML based):

`az pipelines create --org {{organization_url}} --project {{project_name}} --name {{pipeline_name}} --description {{description}} --repository {{repository_name}} --branch {{branch_name}}`

- EN (no matching Chinese example): Delete a specific pipeline:

`az pipelines delete --org {{organization_url}} --project {{project_name}} --id {{pipeline_id}}`

- EN (no matching Chinese example): List pipelines:

`az pipelines list --org {{organization_url}} --project {{project_name}}`

- EN (no matching Chinese example): Enqueue a specific pipeline to run:

`az pipelines run --org {{organization_url}} --project {{project_name}} --name {{pipeline_name}}`

- EN (no matching Chinese example): Get the details of a specific pipeline:

`az pipelines show --org {{organization_url}} --project {{project_name}} --name {{pipeline_name}}`

- EN (no matching Chinese example): Update a specific pipeline:

`az pipelines update --org {{organization_url}} --project {{project_name}} --name {{pipeline_name}} --new-name {{pipeline_new_name}} --new-folder-path {{user1/production_pipelines}}`

- EN (no matching Chinese example): Get a list of agents in a pool:

`az pipelines agent list --org {{organization_url}} --pool-id {{agent_pool}}`
