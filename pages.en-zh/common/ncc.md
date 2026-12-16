# ncc

## English introduction

> Compile a Node.js application into a single file.
> Supports TypeScript, binary addons and dynamic requires.
> More information: <https://github.com/vercel/ncc>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Bundle a Node.js application:

`ncc build {{path/to/file.js}}`

- EN (no matching Chinese example): Bundle and minify a Node.js application:

`ncc build --minify {{path/to/file.js}}`

- EN (no matching Chinese example): Bundle and minify a Node.js application and generate source maps:

`ncc build --source-map {{path/to/file.js}}`

- EN (no matching Chinese example): Automatically recompile on changes to source files:

`ncc build --watch {{path/to/file.js}}`

- EN (no matching Chinese example): Bundle a Node.js application into a temporary directory and run it for testing:

`ncc run {{path/to/file.js}}`

- EN (no matching Chinese example): Clean the `ncc` cache:

`ncc clean cache`
