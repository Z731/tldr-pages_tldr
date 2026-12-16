# fzf

## English introduction

> Command-line fuzzy finder.
> Similar to `sk`.
> More information: <https://github.com/junegunn/fzf>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start fzf on all files in the specified directory:

`find {{path/to/directory}} -type f | fzf`

- EN (no matching Chinese example): Start fzf for running processes:

`ps aux | fzf`

- EN (no matching Chinese example): Select multiple files with `Shift + Tab` and write to a file:

`find {{path/to/directory}} -type f | fzf --multi > {{path/to/file}}`

- EN (no matching Chinese example): Start fzf with a specified query:

`fzf --query "{{query}}"`

- EN (no matching Chinese example): Start fzf on entries that start with core and end with either go, rb, or py:

`fzf --query "^core go$ | rb$ | py$"`

- EN (no matching Chinese example): Start fzf on entries that not match pyc and match exactly travis:

`fzf --query "!pyc 'travis"`
