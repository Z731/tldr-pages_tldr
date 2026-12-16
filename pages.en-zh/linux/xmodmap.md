# xmodmap

## English introduction

> Utility for modifying keymaps and pointer button mappings in X.
> More information: <https://manned.org/xmodmap>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Swap left-click and right-click on the pointer:

`xmodmap -e 'pointer = 3 2 1'`

- EN (no matching Chinese example): Reassign a key on the keyboard to another key:

`xmodmap -e 'keycode {{keycode}} = {{keyname}}'`

- EN (no matching Chinese example): Disable a key on the keyboard:

`xmodmap -e 'keycode {{keycode}} ='`

- EN (no matching Chinese example): Execute all xmodmap expressions in the specified file:

`xmodmap {{path/to/file}}`
