# fd

## English introduction

> An alternative to `find`.
> Aims to be faster and easier to use than `find`.
> More information: <https://github.com/sharkdp/fd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Recursively find files matching a specific pattern in the current directory:

`fd "{{string|regex}}"`

- EN (no matching Chinese example): Find files that begin with `foo`:

`fd "^foo"`

- EN (no matching Chinese example): Find files with a specific extension:

`fd --extension txt`

- EN (no matching Chinese example): Find files in a specific directory:

`fd "{{string|regex}}" {{path/to/directory}}`

- EN (no matching Chinese example): Include ignored and hidden files in the search:

`fd --hidden --no-ignore "{{string|regex}}"`

- EN (no matching Chinese example): Execute a command on each search result returned:

`fd "{{string|regex}}" --exec {{command}}`
