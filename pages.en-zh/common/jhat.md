# jhat

## English introduction

> Java heap analysis tool.
> More information: <https://docs.oracle.com/javase/8/docs/technotes/tools/unix/jhat.html>.

## 中文介绍

> Java 堆分析工具。
> 更多信息：<https://docs.oracle.com/javase/8/docs/technotes/tools/unix/jhat.html>.

## Command examples

- EN: Analyze a heap dump (from `jmap`), view via HTTP on port 7000:

`jhat {{dump_file.bin}}`

- 中文：分析堆转储文件（来自 jmap），通过 http 端口 7000 进行查看：

`jhat {{路径/堆转储文件}}`

- EN: Analyze a heap dump, specifying an alternate port for the http server:

`jhat -p {{port}} {{dump_file.bin}}`

- 中文：分析堆转储文件，为 http 服务指定备用端口：

`jhat -p {{端口}} {{路径/堆转储文件}}`

- EN: Analyze a dump letting `jhat` use up to 8 GB RAM (2-4x dump size recommended):

`jhat -J-mx8G {{dump_file.bin}}`

- 中文：通过 jhat 分析转储文件，指定使用 8GB RAM（建议使用 2-4 倍的转储大小）：

`jhat -J-mx8G {{路径/堆转储文件}}`
