# rga

## English introduction

> Ripgrep wrapper with rich file type searching capabilities.
> More information: <https://github.com/phiresky/ripgrep-all>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search recursively for a pattern in all files in the current directory:

`rga {{regular_expression}}`

- EN (no matching Chinese example): List available adapters:

`rga --rga-list-adapters`

- EN (no matching Chinese example): Change which adapters to use (e.g. ffmpeg, pandoc, poppler etc.):

`rga --rga-adapters={{adapter1,adapter2}} {{regular_expression}}`

- EN (no matching Chinese example): Search for a pattern using the mime type instead of the file extension (slower):

`rga --rga-accurate {{regular_expression}}`

- EN (no matching Chinese example): Display detailed help:

`rga --help`
