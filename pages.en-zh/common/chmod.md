# chmod

## English introduction

> Change the access permissions of a file or directory.
> More information: <https://www.gnu.org/software/coreutils/chmod>.

## 中文介绍

> 修改文件或目录的访问权限。
> 更多信息：<https://www.gnu.org/software/coreutils/chmod>.

## Command examples

- EN: Give the [u]ser who owns a file the right to e[x]ecute it:

`chmod u+x {{path/to/file}}`

- 中文：授予所有者［u］执行［x］文件的权限：

`chmod u+x {{文件}}`

- EN: Give the [u]ser rights to [r]ead and [w]rite to a file/directory:

`chmod u+rw {{path/to/file_or_directory}}`

- 中文：授予所有者［u］读［r］和写［w］文件或目录的权限：

`chmod u+rw {{文件或目录}}`

- EN: Remove e[x]ecutable rights from the [g]roup:

`chmod g-x {{path/to/file}}`

- 中文：移除用户组［g］的文件执行［x］权限：

`chmod g-x {{文件}}`

- EN: Give [a]ll users rights to [r]ead and e[x]ecute:

`chmod a+rx {{path/to/file}}`

- 中文：授予所有用户［a］读［r］以及执行［x］文件的权限：

`chmod a+rx {{文件}}`

- EN: Give [o]thers (not in the file owner's group) the same rights as the [g]roup:

`chmod o=g {{path/to/file}}`

- 中文：授予其他用户［o］（不在所有者用户组）和用户组［g］同样的权限：

`chmod o=g {{文件}}`

- EN: Remove all rights from [o]thers:

`chmod o= {{path/to/file}}`

- 中文：移除其他用户［o］的所有权限：

`chmod o= {{文件}}`

- EN: Change permissions recursively giving [g]roup and [o]thers the ability to [w]rite:

`chmod -R g+w,o+w {{path/to/directory}}`

- 中文：递归授予用户组［g］和其他用户［o］目录下所有文件和子目录的写［w］权限：

`chmod -R g+w,o+w {{目录}}`

- EN: Recursively give [a]ll users [r]ead permissions to files and e[X]ecute permissions to sub-directories within a directory:

`chmod -R a+rX {{path/to/directory}}`

- 中文：递归授予所有用户［a］目录下文件的读［r］权限和子目录的执行［X］权限：

`chmod -R a+rX {{目录}}`
