# xdg-mime

## English introduction

> Query and manage MIME types according to the XDG standard.
> More information: <https://portland.freedesktop.org/doc/xdg-mime.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the MIME type of a file:

`xdg-mime query filetype {{path/to/file}}`

- EN (no matching Chinese example): Display the default application for opening PNGs:

`xdg-mime query default {{image/png}}`

- EN (no matching Chinese example): Display the default application for opening a specific file:

`xdg-mime query default $(xdg-mime query filetype {{path/to/file}})`

- EN (no matching Chinese example): Set imv as the default application for opening PNG and JPEG images:

`xdg-mime default {{imv.desktop}} {{image/png}} {{image/jpeg}}`
