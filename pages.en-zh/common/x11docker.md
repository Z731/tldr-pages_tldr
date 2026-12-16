# x11docker

## English introduction

> Securely run GUI applications and desktop UIs in Docker containers.
> See also `xephyr`.
> More information: <https://github.com/mviereck/x11docker>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Launch VLC in a container:

`x11docker --pulseaudio --share={{$HOME/Videos}} {{jess/vlc}}`

- EN (no matching Chinese example): Launch Xfce in a window:

`x11docker --desktop {{x11docker/xfce}}`

- EN (no matching Chinese example): Launch GNOME in a window:

`x11docker --desktop --gpu --init={{systemd}} {{x11docker/gnome}}`

- EN (no matching Chinese example): Launch KDE Plasma in a window:

`x11docker --desktop --gpu --init={{systemd}} {{x11docker/kde-plasma}}`

- EN (no matching Chinese example): Display help:

`x11docker --help`
