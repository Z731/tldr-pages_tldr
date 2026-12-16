# wacaw

## English

> Command-line tool for macOS to capture both still pictures and video from an attached camera.
> More information: <https://webcam-tools.sourceforge.net>.

- Take a picture from webcam:

`wacaw {{filename}}`

- Record a video:

`wacaw --video {{filename}} --duration {{duration_in_seconds}}`

- Take a picture with custom resolution:

`wacaw --width {{width}} --height {{height}} {{filename}}`

- Copy image just taken to clipboard:

`wacaw --to-clipboard`

- List the devices available:

`wacaw --list-devices`

## 中文

> 一个用于 macOS 的小命令行工具，允许您从连接的摄像头捕获静止图片和视频。
> 更多信息：<https://webcam-tools.sourceforge.net>.

- 从网络摄像机拍照：

`wacaw {{文件名}}`

- 录制视频：

`wacaw --video {{文件名}} -D {{录制多少秒}}`

- 用自定义分辨率拍照：

`wacaw -x {{宽}} -y {{高}} {{文件名}}`

- 将刚拍摄的图像复制到剪贴板：

`wacaw --to-clipboard`

- 可用设备列表：

`wacaw -L`
