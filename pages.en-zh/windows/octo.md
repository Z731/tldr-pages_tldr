# octo

## English introduction

> Command-line tools for Octopus Deploy.
> More information: <https://octopus.com/docs/octopus-rest-api/octo.exe-command-line>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a package:

`octo pack --id={{package_name}}`

- EN (no matching Chinese example): Push a package to a repository on the Octopus server:

`octo push --package={{package_name}}`

- EN (no matching Chinese example): Create a release:

`octo create-release --project={{project_name}} --packageversion={{version}}`

- EN (no matching Chinese example): Deploy a release:

`octo deploy-release --project={{project_name}} --packageversion={{version}} --deployto={{environment_name}} --tenant={{deployment_target}}`
