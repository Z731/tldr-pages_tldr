# sd

## English introduction

> Intuitive find & replace CLI.
> More information: <https://github.com/chmln/sd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Trim some whitespace using a regular expression (output stream: `stdout`):

`{{echo 'lorem ipsum 23   '}} | sd '\s+$' ''`

- EN (no matching Chinese example): Replace words using capture groups (output stream: `stdout`):

`{{echo 'cargo +nightly watch'}} | sd '(\w+)\s+\+(\w+)\s+(\w+)' 'cmd: $1, channel: $2, subcmd: $3'`

- EN (no matching Chinese example): Find and replace in a specific file (output stream: `stdout`):

`sd -p {{'window.fetch'}} {{'fetch'}} {{path/to/file.js}}`

- EN (no matching Chinese example): Find and replace in all files in the current project (output stream: `stdout`):

`sd {{'from "react"'}} {{'from "preact"'}} "$(find . -type f)"`
