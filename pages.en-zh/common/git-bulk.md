# git bulk

## English introduction

> Execute operations on multiple Git repositories.
> Part of `git-extras`.
> More information: <https://github.com/tj/git-extras/blob/master/Commands.md#git-bulk>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Register the current directory as a workspace:

`git bulk --addcurrent {{workspace_name}}`

- EN (no matching Chinese example): Register a workspace for bulk operations:

`git bulk --addworkspace {{workspace_name}} {{/absolute/path/to/repository}}`

- EN (no matching Chinese example): Clone a repository inside a specific directory then register the repository as a workspace:

`git bulk --addworkspace {{workspace_name}} {{/absolute/path/to/parent_directory}} --from {{remote_repository_location}}`

- EN (no matching Chinese example): Clone repositories from a newline-separated list of remote locations then register them as workspaces:

`git bulk --addworkspace {{workspace-name}} {{absolute/path/to/root/directory}} --from {{absolute/path/to/file}}`

- EN (no matching Chinese example): List all registered workspaces:

`git bulk --listall`

- EN (no matching Chinese example): Run a Git command on the repositories of the current workspace:

`git bulk {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Remove a specific workspace:

`git bulk --removeworkspace {{workspace_name}}`

- EN (no matching Chinese example): Remove all workspaces:

`git bulk --purge`
