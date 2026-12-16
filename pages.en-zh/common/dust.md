# dust

## English introduction

> Dust gives an instant overview of which directories are using disk space.
> More information: <https://github.com/bootandy/dust>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display information for the current directory:

`dust`

- EN (no matching Chinese example): Display information for a space-separated list of directories:

`dust {{path/to/directory1}} {{path/to/directory2}}`

- EN (no matching Chinese example): Display 30 directories (defaults to 21):

`dust --number-of-lines {{30}}`

- EN (no matching Chinese example): Display information for the current directory, up to 3 levels deep:

`dust --depth {{3}}`

- EN (no matching Chinese example): Display the biggest directories at the top in descending order:

`dust --reverse`

- EN (no matching Chinese example): Ignore all files and directories with a specific name:

`dust --ignore-directory {{file_or_directory_name}}`

- EN (no matching Chinese example): Do not display percent bars and percentages:

`dust --no-percent-bars`
