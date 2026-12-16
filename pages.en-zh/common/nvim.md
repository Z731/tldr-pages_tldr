# nvim

## English introduction

> Neovim, a programmer's text editor based on Vim, provides several modes for different kinds of text manipulation.
> Pressing `i` in normal mode enters insert mode. `<Esc>` goes back to normal mode, which doesn't allow regular text insertion.
> See also `vim`, `vimtutor`, `vimdiff`.
> More information: <https://neovim.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open a file:

`nvim {{path/to/file}}`

- EN (no matching Chinese example): Enter text editing mode (insert mode):

`<Esc>i`

- EN (no matching Chinese example): Copy ("yank") or cut ("delete") the current line (paste it with `P`):

`<Esc>{{yy|dd}}`

- EN (no matching Chinese example): Enter normal mode and undo the last operation:

`<Esc>u`

- EN (no matching Chinese example): Search for a pattern in the file (press `n`/`N` to go to next/previous match):

`<Esc>/{{search_pattern}}<Enter>`

- EN (no matching Chinese example): Perform a regular expression substitution in the whole file:

`<Esc>:%s/{{regular_expression}}/{{replacement}}/g<Enter>`

- EN (no matching Chinese example): Enter normal mode and save (write) the file, and quit:

`<Esc>:wq<Enter>`

- EN (no matching Chinese example): Quit without saving:

`<Esc>:q!<Enter>`
