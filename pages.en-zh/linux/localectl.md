# localectl

## English introduction

> Control the system locale and keyboard layout settings.
> More information: <https://www.freedesktop.org/software/systemd/man/localectl.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show the current settings of the system locale and keyboard mapping:

`localectl`

- EN (no matching Chinese example): List available locales:

`localectl list-locales`

- EN (no matching Chinese example): Set a system locale variable:

`localectl set-locale {{LANG}}={{en_US.UTF-8}}`

- EN (no matching Chinese example): List available keymaps:

`localectl list-keymaps`

- EN (no matching Chinese example): Set the system keyboard mapping for the console and X11:

`localectl set-keymap {{us}}`
