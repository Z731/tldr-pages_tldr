# mpv

## English introduction

> A audio/video player based on MPlayer.
> More information: <https://mpv.io>.

## 中文介绍

> 一个基于 MPlayer 的音频/视频播放器。
> 更多信息：<https://mpv.io>.

## Command examples

- EN: Play a video or audio file:

`mpv {{path/to/file}}`

- 中文：播放一个音频或视频文件：

`mpv {{文件名}}`

- EN (no matching Chinese example): Play a video or audio file from a URL:

`mpv '{{https://www.youtube.com/watch?v=dQw4w9WgXcQ}}'`

- EN: Jump backward/forward 5 seconds:

`LEFT <or> RIGHT`

- 中文：往后/往前 跳跃 5 秒：

`LEFT <or> RIGHT`

- EN: Jump backward/forward 1 minute:

`DOWN <or> UP`

- 中文：往后/往前 跳跃一分钟：

`DOWN <or> UP`

- EN: Decrease or increase playback speed by 10%:

`[ <or> ]`

- 中文：减少/增加 10% 播放速度：

`[ <or> ]`

- EN: Play a file at a specified speed (0.01 to 100, default 1):

`mpv --speed {{speed}} {{path/to/file}}`

- 中文：以指定速度播放文件（0.01 到 100, 默认是 1）：

`mpv --speed {{速度}} {{文件名}}`

- EN: Play a file using a profile defined in the `mpv.conf` file:

`mpv --profile {{profile_name}} {{path/to/file}}`

- 中文：用 `mpv.conf` 中指定的一个用户配制播放文件：

`mpv --profile {{配制名称}} {{文件名}}`

- EN: Display the output of webcam or other video input device:

`mpv /dev/{{video0}}`

- 中文：播放摄像头或其他设备的输出：

`mpv /dev/{{video0}}`
