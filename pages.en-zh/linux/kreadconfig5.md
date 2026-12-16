# kreadconfig5

## English introduction

> Read KConfig entries for KDE Plasma.
> More information: <https://userbase.kde.org/KDE_System_Administration/Configuration_Files>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Read a key from the global configuration:

`kreadconfig5 --group {{group_name}} --key {{key_name}}`

- EN (no matching Chinese example): Read a key from a specific configuration file:

`kwriteconfig5 --file {{path/to/file}} --group {{group_name}} --key {{key_name}}`

- EN (no matching Chinese example): Check if systemd is used to start the Plasma session:

`kreadconfig5 --file {{startkderc}} --group {{General}} --key {{systemdBoot}}`
