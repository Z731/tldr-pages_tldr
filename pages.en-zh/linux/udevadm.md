# udevadm

## English introduction

> Linux `udev` management tool.
> More information: <https://www.freedesktop.org/software/systemd/man/udevadm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Monitor all device events:

`sudo udevadm monitor`

- EN (no matching Chinese example): Print `uevents` sent out by the kernel:

`sudo udevadm monitor --kernel`

- EN (no matching Chinese example): Print device events after being processed by `udev`:

`sudo udevadm monitor --udev`

- EN (no matching Chinese example): List attributes of a device:

`sudo udevadm info --attribute-walk --path {{/dev/sda1}}`

- EN (no matching Chinese example): Reload all `udev` rules:

`sudo udevadm control --reload-rules`

- EN (no matching Chinese example): Trigger all `udev` rules to run:

`sudo udevadm trigger`
