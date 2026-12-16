# sm

## English introduction

> Displays a short message fullscreen.
> More information: <https://github.com/nomeata/screen-message>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a message in full-screen:

`sm "{{Hello World!}}"`

- EN (no matching Chinese example): Display a message with inverted colors:

`sm -i "{{Hello World!}}"`

- EN (no matching Chinese example): Display a message with a custom foreground color:

`sm -f {{blue}} "{{Hello World!}}"`

- EN (no matching Chinese example): Display a message with a custom background color:

`sm -b {{#008888}} "{{Hello World!}}"`

- EN (no matching Chinese example): Display a message rotated 3 times (in steps of 90 degrees, counterclockwise):

`sm -r {{3}} "{{Hello World!}}"`

- EN (no matching Chinese example): Display a message using the output from another command:

`{{echo "Hello World!"}} | sm -`
