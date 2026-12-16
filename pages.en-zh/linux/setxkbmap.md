# setxkbmap

## English introduction

> Set the keyboard using the X Keyboard Extension.
> More information: <https://manned.org/setxkbmap>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Set the keyboard in French AZERTY:

`setxkbmap {{fr}}`

- EN (no matching Chinese example): Set multiple keyboard layouts, their variants and switching option:

`setxkbmap -layout {{us,de}} -variant {{,qwerty}} -option {{'grp:alt_caps_toggle'}}`

- EN (no matching Chinese example): Get help:

`setxkbmap -help`

- EN (no matching Chinese example): List all layouts:

`localectl list-x11-keymap-layouts`

- EN (no matching Chinese example): List variants for the layout:

`localectl list-x11-keymap-variants {{de}}`

- EN (no matching Chinese example): List available switching options:

`localectl list-x11-keymap-options | grep grp:`
