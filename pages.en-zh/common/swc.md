# swc

## English introduction

> JavaScript and TypeScript compiler written in Rust.
> More information: <https://swc.rs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Transpile a specified input file and output to `stdout`:

`swc {{path/to/file}}`

- EN (no matching Chinese example): Transpile the input file every time it is changed:

`swc {{path/to/file}} --watch`

- EN (no matching Chinese example): Transpile a specified input file and output to a specific file:

`swc {{path/to/input_file}} --out-file {{path/to/output_file}}`

- EN (no matching Chinese example): Transpile a specified input directory and output to a specific directory:

`swc {{path/to/input_directory}} --out-dir {{path/to/output_directory}}`

- EN (no matching Chinese example): Transpile a specified input directory using a specific configuration file:

`swc {{path/to/input_directory}} --config-file {{path/to/.swcrc}}`

- EN (no matching Chinese example): Ignore files in a directory specified using glob path:

`swc {{path/to/input_directory}} --ignore {{ignored_files}}`
