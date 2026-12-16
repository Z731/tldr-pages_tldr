# scrcpy

## English introduction

> Display and control your Android device on a desktop.
> More information: <https://github.com/Genymobile/scrcpy>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a mirror of a connected device:

`scrcpy`

- EN (no matching Chinese example): Display a mirror of a specific device based on its ID or IP address (find it under the `adb devices` command):

`scrcpy --serial {{0123456789abcdef|192.168.0.1:5555}}`

- EN (no matching Chinese example): Start display in fullscreen mode:

`scrcpy --fullscreen`

- EN (no matching Chinese example): Rotate the display screen. Each incremental value adds a 90 degree counterclockwise rotation:

`scrcpy --rotation {{0|1|2|3}}`

- EN (no matching Chinese example): Show touches on physical device:

`scrcpy --show-touches`

- EN (no matching Chinese example): Record display screen:

`scrcpy --record {{path/to/file.mp4}}`

- EN (no matching Chinese example): Set target directory for pushing files to device by drag and drop (non-APK):

`scrcpy --push-target {{path/to/directory}}`
