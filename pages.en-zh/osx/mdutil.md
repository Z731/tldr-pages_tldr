# mdutil

## English introduction

> Manage the metadata stores used by Spotlight for indexing.
> More information: <https://ss64.com/osx/mdutil.html>.

## 中文介绍

> 管理 Spotlight（聚焦搜索）用于搜索的索引数据。
> 更多信息：<https://ss64.com/osx/mdutil.html>.

## Command examples

- EN: Show the indexing status of the startup volume:

`mdutil -s {{/}}`

- 中文：显示指定卷（'/'）的索引状态：

`mdutil -s {{/}}`

- EN: Turn on/off the Spotlight indexing for a given volume:

`mdutil -i {{on|off}} {{path/to/volume}}`

- 中文：打开 / 关闭给定卷的 Spotlight 索引：

`mdutil -i {{on|off}} {{指定卷文件夹}}`

- EN (no matching Chinese example): Turn on/off indexing for all volumes:

`mdutil -a -i {{on|off}}`

- EN: Erase the metadata stores and restart the indexing process:

`mdutil -E {{path/to/volume}}`

- 中文：清除索引数据并重新建立索引：

`mdutil -E {{指定卷文件夹}}`
