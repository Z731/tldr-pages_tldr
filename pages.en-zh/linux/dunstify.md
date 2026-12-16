# dunstify

## English introduction

> A notification tool that is an extension of notify-send, but has more features based around dunst.
> Works with all options that work for notify-send.
> More information: <https://github.com/dunst-project/dunst/wiki/Guides>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show a notification with a given title and message:

`dunstify "{{Title}}" "{{Message}}"`

- EN (no matching Chinese example): Show a notification with specified urgency:

`dunstify "{{Title}}" "{{Message}}" -u {{low|normal|critical}}`

- EN (no matching Chinese example): Specify a message ID (overwrites any previous messages with the same ID):

`dunstify "{{Title}}" "{{Message}}" -r {{123}}`

- EN (no matching Chinese example): To see other possible options:

`notify-send --help`
