# javadoc

## English introduction

> Generate Java API documentation in HTML format from source code.
> More information: <https://docs.oracle.com/en/java/javase/19/docs/specs/man/javadoc.html>.

## 中文介绍

> 从源代码以 HTML 格式生成 Java API 文档。
> 更多信息：<https://docs.oracle.com/en/java/javase/19/docs/specs/man/javadoc.html>.

## Command examples

- EN: Generate documentation for Java source code and save the result in a directory:

`javadoc -d {{path/to/directory/}} {{path/to/java_source_code}}`

- 中文：生成 Java 源代码的文档并将结果保存在文件夹中：

`javadoc -d {{path/to/directory/}} {{path/to/java_source_code}}`

- EN: Generate documentation with a specific encoding:

`javadoc -docencoding {{UTF-8}} {{path/to/java_source_code}}`

- 中文：生成指定编码的文档：

`javadoc -docencoding {{UTF-8}} {{path/to/java_source_code}}`

- EN: Generate documentation excluding some packages:

`javadoc -exclude {{package_list}} {{path/to/java_source_code}}`

- 中文：生成文档时，排除掉某些软件包：

`javadoc -exclude {{package_list}} {{path/to/java_source_code}}`
