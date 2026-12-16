# pnpm

## English introduction

> Fast, disk space efficient package manager for Node.js.
> Manage Node.js projects and their module dependencies.
> More information: <https://pnpm.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a `package.json` file:

`pnpm init`

- EN (no matching Chinese example): Download all the packages listed as dependencies in `package.json`:

`pnpm install`

- EN (no matching Chinese example): Download a specific version of a package and add it to the list of dependencies in `package.json`:

`pnpm add {{module_name}}@{{version}}`

- EN (no matching Chinese example): Download a package and add it to the list of [D]ev dependencies in `package.json`:

`pnpm add -D {{module_name}}`

- EN (no matching Chinese example): Download a package and install it [g]lobally:

`pnpm add -g {{module_name}}`

- EN (no matching Chinese example): Uninstall a package and remove it from the list of dependencies in `package.json`:

`pnpm remove {{module_name}}`

- EN (no matching Chinese example): Print a tree of locally installed modules:

`pnpm list`

- EN (no matching Chinese example): List top-level [g]lobally installed modules:

`pnpm list -g --depth={{0}}`
