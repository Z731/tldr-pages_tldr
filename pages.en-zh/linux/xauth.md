# xauth

## English introduction

> Edit and display the authorization information used in connecting to the X server.
> More information: <https://manned.org/xauth>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start interactive mode with a specific authority file (defaults to `~/.Xauthority`):

`xauth -f {{path/to/file}}`

- EN (no matching Chinese example): Display information about the authority file:

`xauth info`

- EN (no matching Chinese example): Display authorization entries for all the displays:

`xauth list`

- EN (no matching Chinese example): Add an authorization for a specific display:

`xauth add {{display_name}} {{protocol_name}} {{key}}`

- EN (no matching Chinese example): Remove the authorization for a specific display:

`xauth remove {{display_name}}`

- EN (no matching Chinese example): Print the authorization entry for the current display to stdout:

`xauth extract - $DISPLAY`

- EN (no matching Chinese example): Merge the authorization entries from a specific file into the authorization database:

`cat {{path/to/file}} | xauth merge -`

- EN (no matching Chinese example): Display help:

`xauth --help`
