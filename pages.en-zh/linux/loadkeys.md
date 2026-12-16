# loadkeys

## English introduction

> Load the kernel keymap for the console.
> More information: <https://manned.org/loadkeys>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Load a default keymap:

`loadkeys --default`

- EN (no matching Chinese example): Load default keymap when an unusual keymap is loaded and `-` sign cannot be found:

`loadkeys defmap`

- EN (no matching Chinese example): Create a kernel source table:

`loadkeys --mktable`

- EN (no matching Chinese example): Create a binary keymap:

`loadkeys --bkeymap`

- EN (no matching Chinese example): Search and parse keymap without action:

`loadkeys --parse`

- EN (no matching Chinese example): Load the keymap suppressing all output:

`loadkeys --quiet`

- EN (no matching Chinese example): Load a keymap from the specified file for the console:

`loadkeys --console {{/dev/ttyN}} {{/path/to/file}}`

- EN (no matching Chinese example): Use standard names for keymaps of different locales:

`loadkeys --console {{/dev/ttyN}} {{uk}}`
