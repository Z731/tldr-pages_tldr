# ar

## English introduction

> Create, modify, and extract from Unix archives. Typically used for static libraries (`.a`) and Debian packages (`.deb`).
> See also: `tar`.
> More information: <https://manned.org/ar>.

## 中文介绍

> 创建，修改，提取库文件（`.a`, `.so`, `.o`）。
> 更多信息：<https://manned.org/ar>.

## Command examples

- EN: E[x]tract all members from an archive:

`ar x {{path/to/file.a}}`

- 中文：从库文件中提取全部成员：

`ar -x {{a 文件}}`

- EN: Lis[t] contents in a specific archive:

`ar t {{path/to/file.ar}}`

- 中文：列出库文件中的成员：

`ar -t {{a 文件}}`

- EN: [r]eplace or add specific files to an archive:

`ar r {{path/to/file.deb}} {{path/to/debian-binary path/to/control.tar.gz path/to/data.tar.xz ...}}`

- 中文：替换或添加文件到库文件：

`ar -r {{要被添加内容的 a 文件}} {{o 文件 1}} {{o 文件 2}} {{o 文件 3}}`

- EN: In[s]ert an object file index (equivalent to using `ranlib`):

`ar s {{path/to/file.a}}`

- 中文：插入对象文件索引（相当于使用`ranlib`）：

`ar -s {{a 文件}}`

- EN: Create an archive with specific files and an accompanying object file index:

`ar rs {{path/to/file.a}} {{path/to/file1.o path/to/file2.o ...}}`

- 中文：使用文件和附带的目标文件索引创建存档：

`ar -rs {{a 文件}} {{o 文件 1}} {{o 文件 2}} {{o 文件 3}}`
