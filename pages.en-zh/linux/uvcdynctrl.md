# uvcdynctrl

## English introduction

> A libwebcam command-line tool to manage dynamic controls in uvcvideo.
> More information: <https://manned.org/uvcdynctrl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available cameras:

`uvcdynctrl -l`

- EN (no matching Chinese example): Specify the device to use (defaults to `video0`):

`uvcdynctrl -d {{device_name}}`

- EN (no matching Chinese example): List available controls:

`uvcdynctrl -c`

- EN (no matching Chinese example): Set a new control value (for negative values, add -- before {{-value}}):

`uvcdynctrl -s {{control_name}} {{value}}`

- EN (no matching Chinese example): Get the current control value:

`uvcdynctrl -g {{control_name}}`

- EN (no matching Chinese example): Save the state of the current controls to a file:

`uvcdynctrl -W {{filename}}`

- EN (no matching Chinese example): Load the state of the controls from a file:

`uvcdynctrl -L {{filename}}`
