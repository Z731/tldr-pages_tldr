# asciinema

## English

> Record and replay terminal sessions, and optionally share them on asciinema.org.
> More information: <https://asciinema.org/docs/usage>.

- Associate the local install of `asciinema` with an asciinema.org account:

`asciinema auth`

- Make a new recording (once finished, user will be prompted to upload it or save it locally):

`asciinema rec`

- Make a new recording and save it to a local file:

`asciinema rec {{path/to/file}}.cast`

- Replay a terminal recording from a local file:

`asciinema play {{path/to/file}}.cast`

- Replay a terminal recording hosted on asciinema.org:

`asciinema play https://asciinema.org/a/{{cast_id}}`

- Make a new recording, limiting any idle time to at most 2.5 seconds:

`asciinema rec -i {{2.5}}`

- Print the full output of a locally saved recording:

`asciinema cat {{path/to/file}}.cast`

- Upload a locally saved terminal session to asciinema.org:

`asciinema upload {{path/to/file}}.cast`

## 中文

> 录制和播放终端会话，也可以把他们分享到 asciinema.org.
> 更多信息：<https://asciinema.org/docs/usage>.

- 将本地安装的`asciinema`与 asciinema.org 账号关联：

`asciinema auth`

- 进行新的录制（完成后，将提示用户上传或在本地保存）：

`asciinema rec`

- 进行新的录制，保存到本地的文件中：

`asciinema rec {{文件路径}}.cast`

- 从本地文件中播放终端录屏：

`asciinema play {{文件路径}}.cast`

- 在 asciinema.org 中播放终端录屏：

`asciinema play https://asciinema.org/a/{{文件 ID}}`

- 进行新的录制，将闲置时间设置为最多 2.5 秒：

`asciinema rec -i {{2.5}}`

- 打印本地保存的录像的完整输出：

`asciinema cat {{文件路径}}.cast`

- 从本地上传一个录屏到 asciinema.org：

`asciinema upload {{文件路径}}.cast`
