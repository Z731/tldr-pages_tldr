# cs complete dep

## English introduction

> Allows the developer to search for libraries without searching directly on the web but from the command line.
> More information: <https://get-coursier.io/docs/cli-complete>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print which artifacts are published under a specific Maven group identifier:

`cs complete-dep {{group_id}}`

- EN (no matching Chinese example): List published library versions under a specific Maven group identifier and an artifact one:

`cs complete-dep {{group_id}}:{{artifact_id}}`

- EN (no matching Chinese example): Print which artifacts are pubblished under a given Maven groupId searching in the ivy2local:

`cs complete-dep {{group_id}} --repository ivy2local`

- EN (no matching Chinese example): List published artifacts under a Maven group identifier searching in a specific repository and credentials:

`cs complete-dep {{group_id}}:{{artifact_id}} --repository {{repository_url}} --credentials {{user}}:{{password}}`
