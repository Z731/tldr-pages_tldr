# pio device

## English introduction

> Manage and monitor PlatformIO devices.
> More information: <https://docs.platformio.org/en/latest/core/userguide/device/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available serial ports:

`pio device list`

- EN (no matching Chinese example): List all available logical devices:

`pio device list --logical`

- EN (no matching Chinese example): Start an interactive device monitor:

`pio device monitor`

- EN (no matching Chinese example): Start an interactive device monitor and listen to a specific port:

`pio device monitor --port {{/dev/ttyUSBX}}`

- EN (no matching Chinese example): Start an interactive device monitor and set a specific baud rate (defaults to 9600):

`pio device monitor --baud {{57600}}`

- EN (no matching Chinese example): Start an interactive device monitor and set a specific EOL character (defaults to `CRLF`):

`pio device monitor --eol {{CRLF|CR|LF}}`

- EN (no matching Chinese example): Go to the menu of the interactive device monitor:

`Ctrl + T`
