# xprop

## English introduction

> A tool for displaying window and font properties in an X server.
> More information: <https://manned.org/xprop>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the name of the root window:

`xprop -root WM_NAME`

- EN (no matching Chinese example): Display the window manager hints for a window:

`xprop -name "{{window_name}}" WM_HINTS`

- EN (no matching Chinese example): Display the point size of a font:

`xprop -font "{{font_name}}" POINT_SIZE`

- EN (no matching Chinese example): Display all the properties of the window with the id 0x200007:

`xprop -id {{0x200007}}`
