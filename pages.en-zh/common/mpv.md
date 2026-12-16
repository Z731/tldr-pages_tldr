# mpv

## English

> A audio/video player based on MPlayer.
> More information: <https://mpv.io>.

- Play a video or audio file:

`mpv {{path/to/file}}`

- Play a video or audio file from a URL:

`mpv '{{https://www.youtube.com/watch?v=dQw4w9WgXcQ}}'`

- Jump backward/forward 5 seconds:

`LEFT <or> RIGHT`

- Jump backward/forward 1 minute:

`DOWN <or> UP`

- Decrease or increase playback speed by 10%:

`[ <or> ]`

- Play a file at a specified speed (0.01 to 100, default 1):

`mpv --speed {{speed}} {{path/to/file}}`

- Play a file using a profile defined in the `mpv.conf` file:

`mpv --profile {{profile_name}} {{path/to/file}}`

- Display the output of webcam or other video input device:

`mpv /dev/{{video0}}`

## 中文

> 一个基于 MPlayer 的音频/视频播放器。
> 更多信息：<https://mpv.io>.

- 播放一个音频或视频文件：

`mpv {{文件名}}`

- 往后/往前 跳跃 5 秒：

`LEFT <or> RIGHT`

- 往后/往前 跳跃一分钟：

`DOWN <or> UP`

- 减少/增加 10% 播放速度：

`[ <or> ]`

- 以指定速度播放文件（0.01 到 100, 默认是 1）：

`mpv --speed {{速度}} {{文件名}}`

- 用 `mpv.conf` 中指定的一个用户配制播放文件：

`mpv --profile {{配制名称}} {{文件名}}`

- 播放摄像头或其他设备的输出：

`mpv /dev/{{video0}}`
