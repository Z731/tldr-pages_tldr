# xdotool

## English introduction

> Command-line automation for X11.
> More information: <https://manned.org/xdotool>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Retrieve the X-Windows window ID of the running Firefox window(s):

`xdotool search --onlyvisible --name {{firefox}}`

- EN (no matching Chinese example): Click the right mouse button:

`xdotool click {{3}}`

- EN (no matching Chinese example): Get the ID of the currently active window:

`xdotool getactivewindow`

- EN (no matching Chinese example): Focus on the window with ID of 12345:

`xdotool windowfocus --sync {{12345}}`

- EN (no matching Chinese example): Type a message, with a 500ms delay for each letter:

`xdotool type --delay {{500}} "Hello world"`

- EN (no matching Chinese example): Press the enter key:

`xdotool key {{KP_Enter}}`
