# dbus-daemon

## English introduction

> The D-Bus message daemon, allowing multiple programs to exchange messages.
> More information: <https://www.freedesktop.org/wiki/Software/dbus/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run the daemon with a configuration file:

`dbus-daemon --config-file {{path/to/file}}`

- EN (no matching Chinese example): Run the daemon with the standard per-login-session message bus configuration:

`dbus-daemon --session`

- EN (no matching Chinese example): Run the daemon with the standard systemwide message bus configuration:

`dbus-daemon --system`

- EN (no matching Chinese example): Set the address to listen on and override the configuration value for it:

`dbus-daemon --address {{address}}`

- EN (no matching Chinese example): Output the process ID to `stdout`:

`dbus-daemon --print-pid`

- EN (no matching Chinese example): Force the message bus to write to the system log for messages:

`dbus-daemon --syslog`
