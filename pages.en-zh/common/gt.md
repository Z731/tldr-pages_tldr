# gt

## English introduction

> Create and manage sequences of dependent code changes (stacks) for Git and GitHub.
> More information: <https://docs.graphite.dev>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Authenticate the CLI with Graphite's API:

`gt auth --token {{graphite_cli_auth_token}}`

- EN (no matching Chinese example): Initialise `gt` for the repository in the current directory:

`gt repo init`

- EN (no matching Chinese example): Create a new branch stacked on top of the current branch and commit staged changes:

`gt branch create {{branch_name}}`

- EN (no matching Chinese example): Create a new commit and fix upstack branches:

`gt commit create -m {{commit_message}}`

- EN (no matching Chinese example): Force push all branches in the current stack to GitHub and create or update PRs:

`gt stack submit`

- EN (no matching Chinese example): Log all tracked stacks:

`gt log short`

- EN (no matching Chinese example): Print help for a specified subcommand:

`gt {{subcommand}} --help`
