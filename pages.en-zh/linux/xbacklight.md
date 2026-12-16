# xbacklight

## English introduction

> Utility to adjust backlight brightness using the RandR extension.
> More information: <https://gitlab.freedesktop.org/xorg/app/xbacklight>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Get the current screen brightness as a percentage:

`xbacklight`

- EN (no matching Chinese example): Set the screen brightness to 40%:

`xbacklight -set {{40}}`

- EN (no matching Chinese example): Increase current brightness by 25%:

`xbacklight -inc {{25}}`

- EN (no matching Chinese example): Decrease current brightness by 75%:

`xbacklight -dec {{75}}`

- EN (no matching Chinese example): Increase backlight to 100%, over 60 seconds (value given in ms), using 60 steps:

`xbacklight -set {{100}} -time {{60000}} -steps {{60}}`
