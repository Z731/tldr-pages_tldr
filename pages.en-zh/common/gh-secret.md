# gh secret

## English introduction

> Manage GitHub secrets from the command-line.
> More information: <https://cli.github.com/manual/gh_secret>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List secret keys for the current repository:

`gh secret list`

- EN (no matching Chinese example): List secret keys for a specific organization:

`gh secret list --org {{organization}}`

- EN (no matching Chinese example): List secret keys for a specific repository:

`gh secret list --repo {{owner}}/{{repository}}`

- EN (no matching Chinese example): Set a secret for the current repository (user will be prompted for the value):

`gh secret set {{name}}`

- EN (no matching Chinese example): Set a secret from a file for the current repository:

`gh secret set {{name}} < {{path/to/file}}`

- EN (no matching Chinese example): Set an organization secret for specific repositories:

`gh secret set {{name}} --org {{organization}} --repos {{repository1,repository2}}`

- EN (no matching Chinese example): Remove a secret for the current repository:

`gh secret remove {{name}}`

- EN (no matching Chinese example): Remove a secret for a specific organization:

`gh secret remove {{name}} --org {{organization}}`
