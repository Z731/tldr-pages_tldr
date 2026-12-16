# corepack

## English introduction

> Zero-runtime-dependency package acting as bridge between Node projects and their package managers.
> More information: <https://github.com/nodejs/corepack>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add the Corepack shims to the Node.js installation directory to make them available as global commands:

`corepack enable`

- EN (no matching Chinese example): Add the Corepack shims to a specific directory:

`corepack enable --install-directory {{path/to/directory}}`

- EN (no matching Chinese example): Remove the Corepack shims from the Node.js installation directory:

`corepack disable`

- EN (no matching Chinese example): Prepare a specific package manager:

`corepack prepare {{package_manager}}@{{version}} --activate`

- EN (no matching Chinese example): Prepare the package manager configured for the project in the current path:

`corepack prepare`

- EN (no matching Chinese example): Use a package manager without installing it as a global command:

`corepack {{npm|pnpm|yarn}} {{package_manager_arguments}}`

- EN (no matching Chinese example): Install a package manager from the specified archive:

`corepack hydrate {{path/to/corepack.tgz}}`

- EN (no matching Chinese example): Display help for a subcommand:

`corepack {{subcommand}} --help`
