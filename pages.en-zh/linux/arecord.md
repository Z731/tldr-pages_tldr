# arecord

## English introduction

> Sound recorder for ALSA soundcard driver.
> More information: <https://manned.org/arecord>.

## 中文介绍

> ALSA 声卡驱动的声音录制器。
> 更多信息：<https://manned.org/arecord>.

## Command examples

- EN: Record a snippet in "CD" quality (finish with Ctrl-C when done):

`arecord -vv --format=cd {{path/to/file.wav}}`

- 中文：以 "CD" 质量录制一段声音（录制结束以 Ctrl-C 停止）：

`arecord -vv --format=cd {{路径/文件名.wav}}`

- EN: Record a snippet in "CD" quality, with a fixed duration of 10 seconds:

`arecord -vv --format=cd --duration={{10}} {{path/to/file.wav}}`

- 中文：以 "CD" 质量录制 10 秒钟声音：

`arecord -vv --format=cd --duration={{10}} {{路径/文件名.wav}}`

- EN: Record a snippet and save it as an MP3 (finish with Ctrl-C when done):

`arecord -vv --format=cd --file-type raw | lame -r - {{path/to/file.mp3}}`

- 中文：录制一段声音并以 mp3 格式保存（录制结束以 Ctrl-C 停止）：

`arecord -vv --format=cd --file-type raw | lame -r - {{路径/文件名.mp3}}`

- EN: List all sound cards and digital audio devices:

`arecord --list-devices`

- 中文：列出所有的声卡和数字音频设备：

`arecord --list-devices`

- EN: Allow interactive interface (e.g. use space-bar or enter to play or pause):

`arecord --interactive`

- 中文：允许交互式界面（例如使用空格键或回车键来播放或暂停）：

`arecord --interactive`
