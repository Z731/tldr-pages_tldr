# amixer

## English introduction

> Mixer for ALSA soundcard driver.
> More information: <https://manned.org/amixer>.

## 中文介绍

> ALSA 声卡驱动程序的混合器。
> 更多信息：<https://manned.org/amixer>.

## Command examples

- EN: Turn up the master volume by 10%:

`amixer -D pulse sset Master {{10%+}}`

- 中文：增加 10% 的主音量：

`amixer -D pulse sset Master {{10%+}}`

- EN: Turn down the master volume by 10%:

`amixer -D pulse sset Master {{10%-}}`

- 中文：降低 10% 的主音量：

`amixer -D pulse sset Master {{10%-}}`
