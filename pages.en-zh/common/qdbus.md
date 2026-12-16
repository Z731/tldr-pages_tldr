# qdbus

## English introduction

> Inter-Process Communication (IPC) and Remote Procedure Calling (RPC) mechanism originally developed for Linux.
> More information: <https://doc.qt.io/qt-5/qtdbus-index.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List available service names:

`qdbus`

- EN (no matching Chinese example): List object paths for a specific service:

`qdbus {{service_name}}`

- EN (no matching Chinese example): List methods, signals and properties available on a specific object:

`qdbus {{service_name}} {{/path/to/object}}`

- EN (no matching Chinese example): Execute a specific method passing arguments and display the returned value:

`qdbus {{service_name}} {{/path/to/object}} {{method_name}} {{argument1}} {{argument2}}`

- EN (no matching Chinese example): Display the current brightness value in a KDE Plasma session:

`qdbus {{org.kde.Solid.PowerManagement}} {{/org/kde/Solid/PowerManagement/Actions/BrightnessControl}} {{org.kde.Solid.PowerManagement.Actions.BrightnessControl.brightness}}`

- EN (no matching Chinese example): Set a specific brightness to a KDE Plasma session:

`qdbus {{org.kde.Solid.PowerManagement}} {{/org/kde/Solid/PowerManagement/Actions/BrightnessControl}} {{org.kde.Solid.PowerManagement.Actions.BrightnessControl.setBrightness}} {{5000}}`

- EN (no matching Chinese example): Invoke volume up shortcut in a KDE Plasma session:

`qdbus {{org.kde.kglobalaccel}} {{/component/kmix}} {{invokeShortcut}} "{{increase_volume}}"`

- EN (no matching Chinese example): Display help:

`qdbus --help`
