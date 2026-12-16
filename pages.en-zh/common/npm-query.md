# npm query

## English introduction

> Print an array of dependency objects using CSS-like selectors.
> More information: <https://docs.npmjs.com/cli/v8/commands/npm-query>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print direct dependencies:

`npm query ':root > *'`

- EN (no matching Chinese example): Print all direct production/development dependencies:

`npm query ':root > .{{prod|dev}}'`

- EN (no matching Chinese example): Print dependencies with a specific name:

`npm query '#{{package_name}}'`

- EN (no matching Chinese example): Print dependencies with a specific name and within a semantic versioning range:

`npm query #{{package_name}}@{{semantic_version}}`

- EN (no matching Chinese example): Print dependencies which have no dependencies:

`npm query ':empty'`

- EN (no matching Chinese example): Find all dependencies with postinstall scripts and uninstall them:

`npm query ":attr(scripts, [postinstall])" | jq 'map(.name) | join("\n")' -r | xargs -I {} npm uninstall {}`

- EN (no matching Chinese example): Find all Git dependencies and print which application requires them:

`npm query ":type(git)" | jq 'map(.name)' | xargs -I {} npm why {}`
