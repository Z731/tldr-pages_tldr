# dex

## English introduction

> DesktopEntry Execution is a program to generate and execute DesktopEntry files of the Application type.
> More information: <https://github.com/jceb/dex>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute all programs in the autostart folders:

`dex --autostart`

- EN (no matching Chinese example): Execute all programs in the specified folders:

`dex --autostart --search-paths {{path/to/directory1}}:{{path/to/directory2}}:{{path/to/directory3}}:`

- EN (no matching Chinese example): Preview the programs would be executed in a GNOME specific autostart:

`dex --autostart --environment {{GNOME}}`

- EN (no matching Chinese example): Preview the programs would be executed in a regular autostart:

`dex --autostart --dry-run`

- EN (no matching Chinese example): Preview the value of the DesktopEntry property `Name`:

`dex --property {{Name}} {{path/to/file.desktop}}`

- EN (no matching Chinese example): Create a DesktopEntry for a program in the current directory:

`dex --create {{path/to/file.desktop}}`

- EN (no matching Chinese example): Execute a single program (with `Terminal=true` in the desktop file) in the given terminal:

`dex --term {{terminal}} {{path/to/file.desktop}}`
