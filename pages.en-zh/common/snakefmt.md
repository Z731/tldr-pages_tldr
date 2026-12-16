# snakefmt

## English introduction

> Format Snakemake files.
> More information: <https://github.com/snakemake/snakefmt>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Format a specific Snakefile:

`snakefmt {{path/to/snakefile}}`

- EN (no matching Chinese example): Format all Snakefiles recursively in a specific directory:

`snakefmt {{path/to/directory}}`

- EN (no matching Chinese example): Format a file using a specific configuration file:

`snakefmt --config {{path/to/config.toml}} {{path/to/snakefile}}`

- EN (no matching Chinese example): Format a file using a specific maximum line length:

`snakefmt --line-length {{100}} {{path/to/snakefile}}`

- EN (no matching Chinese example): Display the changes that would be performed without performing them (dry-run):

`snakefmt --diff {{path/to/snakefile}}`
