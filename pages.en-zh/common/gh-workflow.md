# gh workflow

## English introduction

> List, view, and run GitHub Actions workflows.
> More information: <https://cli.github.com/manual/gh_workflow>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Interactively select a workflow to view the latest jobs for:

`gh workflow view`

- EN (no matching Chinese example): View a specific workflow in the default browser:

`gh workflow view {{id|workflow_name|filename.yml}} --web`

- EN (no matching Chinese example): Display the YAML definition of a specific workflow:

`gh workflow view {{id|workflow_name|filename.yml}} --yaml`

- EN (no matching Chinese example): Display the YAML definition for a specific Git branch or tag:

`gh workflow view {{id|workflow_name|filename.yml}} --ref {{branch_or_tag_name}} --yaml`

- EN (no matching Chinese example): List workflow files (use `--all` to include disabled workflows):

`gh workflow list`

- EN (no matching Chinese example): Run a manual workflow with parameters:

`gh workflow run {{id|workflow_name|filename.yml}} --raw-field {{param1}}={{value1}} --raw-field {{param2}}={{value2}}`

- EN (no matching Chinese example): Run a manual workflow using a specific branch or tag with JSON parameters from `stdin`:

`echo '{{{"param1":"value1", "param2":"value2"}}}' | gh workflow run {{id|workflow_name|filename.yml}} --ref {{branch_or_tag_name}}`

- EN (no matching Chinese example): Enable or disable a specific workflow:

`gh workflow {{enable|disable}} {{id|workflow_name|filename.yml}}`
