# msbuild

## English introduction

> The Microsoft build tool for Visual Studio project solutions.
> More information: <https://learn.microsoft.com/visualstudio/msbuild>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Build the first project file in the current directory:

`msbuild`

- EN (no matching Chinese example): Build a specific project file:

`msbuild {{path/to/project_file}}`

- EN (no matching Chinese example): Set one or more semicolon-separated targets to build:

`msbuild {{path/to/project_file}} /target:{{targets}}`

- EN (no matching Chinese example): Set one or more semicolon-separated properties:

`msbuild {{path/to/project_file}} /property:{{name=value}}`

- EN (no matching Chinese example): Set the build tools version to use:

`msbuild {{path/to/project_file}} /toolsversion:{{version}}`

- EN (no matching Chinese example): Display detailed information at the end of the log about how the project was configured:

`msbuild {{path/to/project_file}} /detailedsummary`

- EN (no matching Chinese example): Display detailed help information:

`msbuild /help`
