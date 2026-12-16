# scalafmt

## English introduction

> Code formatter for Scala.
> Configurations are stored in the `.scalafmt.conf` file.
> More information: <https://scalameta.org/scalafmt>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Reformat all `.scala` files in the current directory recursively:

`scalafmt`

- EN (no matching Chinese example): Reformat specific files or directories with a custom formatting configuration:

`scalafmt --config {{path/to/.scalafmt.conf}} {{path/to/file_or_directory}} {{path/to/file_or_directory}} {{...}}`

- EN (no matching Chinese example): Check if files are correctly formatted, returning `0` if all files respect the formatting style:

`scalafmt --config {{path/to/.scalafmt.conf}} --test`

- EN (no matching Chinese example): Exclude files or directories:

`scalafmt --exclude {{path/to/file_or_directory}} {{...}}`

- EN (no matching Chinese example): Format only files that were edited against the current Git branch:

`scalafmt --config {{path/to/.scalafmt.conf}} --mode diff`
