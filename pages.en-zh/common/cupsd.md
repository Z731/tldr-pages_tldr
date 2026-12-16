# cupsd

## English introduction

> Server daemon for the CUPS print server.
> More information: <https://www.cups.org/doc/man-cupsd.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start `cupsd` in the background, aka. as a daemon:

`cupsd`

- EN (no matching Chinese example): Start `cupsd` on the [f]oreground:

`cupsd -f`

- EN (no matching Chinese example): [l]aunch `cupsd` on-demand (commonly used by `launchd` or `systemd`):

`cupsd -l`

- EN (no matching Chinese example): Start `cupsd` using the specified [`c`]`upsd.conf` configuration file:

`cupsd -c {{path/to/cupsd.conf}}`

- EN (no matching Chinese example): Start `cupsd` using the specified `cups-file`[`s`]`.conf` configuration file:

`cupsd -s {{path/to/cups-files.conf}}`

- EN (no matching Chinese example): [t]est the [`c`]`upsd.conf` configuration file for errors:

`cupsd -t -c {{path/to/cupsd.conf}}`

- EN (no matching Chinese example): [t]est the `cups-file`[`s`]`.conf` configuration file for errors:

`cupsd -t -s {{path/to/cups-files.conf}}`

- EN (no matching Chinese example): Display all available options:

`cupsd -h`
