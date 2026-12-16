# ts-node

## English introduction

> Run TypeScript code directly, without any compiling.
> More information: <https://typestrong.org/ts-node>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute a TypeScript file without compiling (`node` + `tsc`):

`ts-node {{path/to/file.ts}}`

- EN (no matching Chinese example): Execute a TypeScript file without loading `tsconfig.json`:

`ts-node --skip-project {{path/to/file.ts}}`

- EN (no matching Chinese example): Evaluate TypeScript code passed as a literal on the command-line:

`ts-node --eval '{{console.log("Hello World")}}'`

- EN (no matching Chinese example): Execute a TypeScript file in script mode:

`ts-node --script-mode {{path/to/file.ts}}`

- EN (no matching Chinese example): Transpile a TypeScript file to JavaScript without executing it:

`ts-node --transpile-only {{path/to/file.ts}}`

- EN (no matching Chinese example): Display TS-Node help:

`ts-node --help`
