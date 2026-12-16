# beep

## English introduction

> A utility to beep the PC speaker.
> More information: <https://github.com/spkr-beep/beep>.

## 中文介绍

> 让电脑扬声器发出哔哔声的实用程序。
> 更多信息：<https://github.com/spkr-beep/beep>.

## Command examples

- EN: Play a beep:

`beep`

- 中文：播放哔哔声：

`beep`

- EN: Play a beep that repeats:

`beep -r {{repetitions}}`

- 中文：重复播放哔哔声：

`beep -r {{重复次数}}`

- EN: Play a beep at a specified frequency (Hz) and duration (milliseconds):

`beep -f {{frequency}} -l {{duration}}`

- 中文：指定频率（Hz）和持续时间（毫秒）播放哔哔声：

`beep -f {{频率}} -l {{持续时间}}`

- EN: Play each new frequency and duration as a distinct beep:

`beep -f {{frequency}} -l {{duration}} -n -f {{frequency}} -l {{duration}}`

- 中文：将每个新的频率和持续时间作为单独的哔哔声播放：

`beep -f {{频率}} -l {{持续时间}} -n -f {{频率}} -l {{持续时间}}`

- EN: Play the C major scale:

`beep -f {{262}} -n -f {{294}} -n -f {{330}} -n -f {{349}} -n -f {{392}} -n -f {{440}} -n -f {{494}} -n -f {{523}}`

- 中文：播放 C 大调：

`beep -f {{262}} -n -f {{294}} -n -f {{330}} -n -f {{349}} -n -f {{392}} -n -f {{440}} -n -f {{494}} -n -f {{523}}`
