# sk

## English introduction

> Fuzzy finder written in Rust.
> Similar to `fzf`.
> More information: <https://github.com/lotabout/skim>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start skim on all files in the specified directory:

`find {{path/to/directory}} -type f | sk`

- EN (no matching Chinese example): Start skim for running processes:

`ps aux | sk`

- EN (no matching Chinese example): Start skim with a specified query:

`sk --query "{{query}}"`

- EN (no matching Chinese example): Select multiple files with `Shift + Tab` and write to a file:

`find {{path/to/directory}} -type f | sk --multi > {{path/to/file}}`
