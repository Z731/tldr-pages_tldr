# emulator

## English introduction

> Manager Android emulators from the command-line.
> More information: <https://developer.android.com/studio/run/emulator-commandline>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the help:

`emulator -help`

- EN (no matching Chinese example): Start an Android emulator device:

`emulator -avd {{name}}`

- EN (no matching Chinese example): Display the webcams on your development computer that are available for emulation:

`emulator -avd {{name}} -webcam-list`

- EN (no matching Chinese example): Start an emulator overriding the facing back camera setting (use `-camera-front` for front camera):

`emulator -avd {{name}} -camera-back {{none|emulated|webcamN}}`

- EN (no matching Chinese example): Start an emulator, with a maximum network speed:

`emulator -avd {{name}} -netspeed {{gsm|hscsd|gprs|edge|hsdpa|lte|evdo|full}}`

- EN (no matching Chinese example): Start an emulator with network latency:

`emulator -avd {{name}} -netdelay {{gsm|hscsd|gprs|edge|hsdpa|lte|evdo|none}}`

- EN (no matching Chinese example): Start an emulator, making all TCP connections through a specified HTTP/HTTPS proxy (port number is required):

`emulator -avd {{name}} -http-proxy {{https://example.com:80}}`

- EN (no matching Chinese example): Start an emulator with a given SD card partition image file:

`emulator -avd {{name}} -sdcard {{path/to/sdcard.img}}`
