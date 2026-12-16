# Xephyr

## English introduction

> A nested X server that runs as an X application.
> More information: <https://manned.org/xserver-xephyr>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a black window with display ID ":2":

`Xephyr -br -ac -noreset -screen {{800x600}} {{:2}}`

- EN (no matching Chinese example): Start an X application on the new screen:

`DISPLAY=:2 {{command_name}}`
