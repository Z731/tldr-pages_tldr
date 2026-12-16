# kwriteconfig5

## English introduction

> Write KConfig entries for KDE Plasma.
> More information: <https://userbase.kde.org/KDE_System_Administration/Configuration_Files>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display help:

`kwriteconfig5 --help`

- EN (no matching Chinese example): Set a global configuration key:

`kwriteconfig5 --group {{group_name}} --key {{key}} {{value}}`

- EN (no matching Chinese example): Set a key in a specific configuration file:

`kwriteconfig5 --file {{path/to/file}} --group {{group_name}} --key {{key}} {{value}}`

- EN (no matching Chinese example): Delete a key:

`kwriteconfig5 --group {{group_name}} --key {{key}} --delete`

- EN (no matching Chinese example): Use systemd to start the Plasma session when available:

`kwriteconfig5 --file {{startkderc}} --group {{General}} --key {{systemdBoot}} {{true}}`

- EN (no matching Chinese example): Hide the title bar when a window is maximized (like Ubuntu):

`kwriteconfig5 --file {{~/.config/kwinrc}} --group {{Windows}} --key {{BorderlessMaximizedWindows}} {{true}}`

- EN (no matching Chinese example): Configure KRunner to open with the Meta (Command/Windows) global hotkey:

`kwriteconfig5 --file {{~/.config/kwinrc}} --group {{ModifierOnlyShortcuts}} --key {{Meta}} {{"org.kde.kglobalaccel,/component/krunner_desktop,org.kde.kglobalaccel.Component,invokeShortcut,_launch"}}`
