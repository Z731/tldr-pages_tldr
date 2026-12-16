# screenkey

## English introduction

> A screencast tool to display keys pressed.
> More information: <https://www.thregr.org/~wavexx/software/screenkey/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display keys which are currently being pressed on the screen:

`screenkey`

- EN (no matching Chinese example): Display keys and mouse buttons which are currently being pressed on the screen:

`screenkey --mouse`

- EN (no matching Chinese example): Launch the settings menu of screenkey:

`screenkey --show-settings`

- EN (no matching Chinese example): Launch screenkey at a specific position:

`screenkey --position {{top|center|bottom|fixed}}`

- EN (no matching Chinese example): Change the format of the key modifiers displayed on screen:

`screenkey --mods-mode {{normal|emacs|mac|win|tux}}`

- EN (no matching Chinese example): Change the appearance of screenkey:

`screenkey --bg-color "{{#a1b2c3}}" --font {{Hack}} --font-color {{yellow}} --opacity {{0.8}}`

- EN (no matching Chinese example): Drag and select a window on screen to display screenkey:

`screenkey --position fixed --geometry {{$(slop -n -f '%g')}}`
