# npx

## English introduction

> Execute binaries from `npm` packages.
> More information: <https://github.com/npm/npx>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute the binary from a given npm module:

`npx {{module_name}} {{command_arguments}}`

- EN (no matching Chinese example): In case a package has multiple binaries, specify the package name along with the binary:

`npx --package {{package_name}} {{module_name}}`

- EN (no matching Chinese example): Run a command if it exists in the current path or in `node_modules/.bin`:

`npx --no-install {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Execute the binary from a given npm module suppressing any output from `npx` itself:

`npx --quiet {{module_name}} {{command_arguments}}`

- EN (no matching Chinese example): Display help:

`npx --help`
