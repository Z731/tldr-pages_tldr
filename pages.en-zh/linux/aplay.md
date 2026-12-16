# aplay

## English introduction

> Command-line sound player for ALSA soundcard driver.
> More information: <https://manned.org/aplay>.

## 中文介绍

> ALSA 声卡驱动程序的命令行声音播放器。
> 更多信息：<https://manned.org/aplay>.

## Command examples

- EN: Play a specific file (sampling rate, bit depth, etc. will be automatically determined for the file format):

`aplay {{path/to/file}}`

- 中文：播放一个文件（会自动根据文件格式确定采样率、位深等）：

`aplay {{文件路径}}`

- EN: Play the first 10 seconds of a specific file at 2500 Hz:

`aplay --duration={{10}} --rate={{2500}} {{path/to/file}}`

- 中文：以 2500 Hz 播放指定文件的前 10 秒：

`aplay --duration={{10}} --rate={{2500}} {{文件路径}}`

- EN: Play the raw file as a 22050 Hz, mono, 8-bit, Mu-Law `.au` file:

`aplay --channels={{1}} --file-type {{raw}} --rate={{22050}} --format={{mu_law}} {{path/to/file}}`

- 中文：以 22050 Hz，mono，8-bit，Mu-Law 和 `.au` 格式来播放指定原始文件：

`aplay --channels={{1}} --file-type {{raw}} --rate={{22050}} --format={{mu_law}} {{文件路径}}`
