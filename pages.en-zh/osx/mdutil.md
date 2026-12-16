# mdutil

## English

> Manage the metadata stores used by Spotlight for indexing.
> More information: <https://ss64.com/osx/mdutil.html>.

- Show the indexing status of the startup volume:

`mdutil -s {{/}}`

- Turn on/off the Spotlight indexing for a given volume:

`mdutil -i {{on|off}} {{path/to/volume}}`

- Turn on/off indexing for all volumes:

`mdutil -a -i {{on|off}}`

- Erase the metadata stores and restart the indexing process:

`mdutil -E {{path/to/volume}}`

## 中文

> 管理 Spotlight（聚焦搜索）用于搜索的索引数据。
> 更多信息：<https://ss64.com/osx/mdutil.html>.

- 显示指定卷（'/'）的索引状态：

`mdutil -s {{/}}`

- 打开 / 关闭给定卷的 Spotlight 索引：

`mdutil -i {{on|off}} {{指定卷文件夹}}`

- 清除索引数据并重新建立索引：

`mdutil -E {{指定卷文件夹}}`
