# jmap

## English introduction

> Java memory map tool.
> More information: <https://docs.oracle.com/javase/7/docs/technotes/tools/share/jmap.html>.

## 中文介绍

> Java 内存映射工具。
> 更多信息：<https://docs.oracle.com/javase/7/docs/technotes/tools/share/jmap.html>.

## Command examples

- EN: Print shared object mappings for a Java process (output like pmap):

`jmap {{java_pid}}`

- 中文：打印 Java 进程的共享对象映射（类似 pmap 的输出）：

`jmap {{Java 进程号}}`

- EN: Print heap summary information:

`jmap -heap {{filename.jar}} {{java_pid}}`

- 中文：打印堆摘要信息：

`jmap -heap {{Java 进程号}}`

- EN: Print histogram of heap usage by type:

`jmap -histo {{java_pid}}`

- 中文：按类型打印堆使用的直方图：

`jmap -histo {{Java 进程号}}`

- EN: Dump contents of the heap into a binary file for analysis with jhat:

`jmap -dump:format=b,file={{path/to/file}} {{java_pid}}`

- 中文：将堆的内容转储到二进制文件中以使用 jhat 进行分析：

`jmap -dump:format=b,file={{导出文件名}} {{Java 进程号}}`
