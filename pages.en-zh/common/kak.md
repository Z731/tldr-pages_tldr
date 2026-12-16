# kak

## English introduction

> Kakoune is a mode-based code editor implementing the "multiple selections" paradigm.
> Data can be selected and simultaneously edited in different locations, using multiple selections; users can also connect to the same session for collaborative editing.
> More information: <https://kakoune.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open a file and enter normal mode, to execute commands:

`kak {{path/to/file}}`

- EN (no matching Chinese example): Enter insert mode from normal mode, to write text into the file:

`i`

- EN (no matching Chinese example): Escape insert mode, to go back to normal mode:

`<Escape>`

- EN (no matching Chinese example): Replace all instances of "foo" in the current file with "bar":

`%s{{foo}}<Enter>c{{bar}}<Escape>`

- EN (no matching Chinese example): Unselect all secondary selections, and keep only the main one:

`<Space>`

- EN (no matching Chinese example): Search for numbers and select the first two:

`/\d+<Enter>N`

- EN (no matching Chinese example): Insert the contents of a file:

`!cat {{path/to/file}}<Enter>`

- EN (no matching Chinese example): Save the current file:

`:w<Enter>`
