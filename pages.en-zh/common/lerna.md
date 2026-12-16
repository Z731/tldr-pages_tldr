# lerna

## English introduction

> A tool for managing JavaScript projects with multiple packages.
> More information: <https://lerna.js.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize project files (`lerna.json`, `package.json`, `.git`, etc.):

`lerna init`

- EN (no matching Chinese example): Install all external dependencies of each package and symlink together local dependencies:

`lerna bootstrap`

- EN (no matching Chinese example): Run a specific script for every package that contains it in its `package.json`:

`lerna run {{script}}`

- EN (no matching Chinese example): Execute an arbitrary shell command in every package:

`lerna exec -- {{ls}}`

- EN (no matching Chinese example): Publish all packages that have changed since the last release:

`lerna publish`
