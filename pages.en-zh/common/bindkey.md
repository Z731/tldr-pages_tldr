# bindkey

## English introduction

> Add keybindings to Z-Shell.
> More information: <https://zsh.sourceforge.io/Guide/zshguide04.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Bind a hotkey to a specific command:

`bindkey "{{^k}}" {{kill-line}}`

- EN (no matching Chinese example): Bind a hotkey to a specific key sequence:

`bindkey -s '^o' 'cd ..\n'`

- EN (no matching Chinese example): View keymaps:

`bindkey -l`

- EN (no matching Chinese example): View the hotkey in a keymap:

`bindkey -M main`
