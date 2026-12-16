# phpstan

## English introduction

> A PHP static analysis tool to discover bugs in code.
> More information: <https://github.com/phpstan/phpstan>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display available options for analysis:

`phpstan analyse --help`

- EN (no matching Chinese example): Analyze the specified space-separated directories:

`phpstan analyse {{path/to/directory}}`

- EN (no matching Chinese example): Analyze a directory using a configuration file:

`phpstan analyse {{path/to/directory}} --configuration {{path/to/config}}`

- EN (no matching Chinese example): Analyze using a specific rule level (0-7, higher is stricter):

`phpstan analyse {{path/to/directory}} --level {{level}}`

- EN (no matching Chinese example): Specify an autoload file to load before analyzing:

`phpstan analyse {{path/to/directory}} --autoload-file {{path/to/autoload_file}}`

- EN (no matching Chinese example): Specify a memory limit during analysis:

`phpstan analyse {{path/to/directory}} --memory-limit {{memory_limit}}`
