# jar

## English

> Java applications/libraries packager.
> More information: <https://docs.oracle.com/javase/tutorial/deployment/jar/basicsindex.html>.

- Recursively archive all files in the current directory into a .jar file:

`jar cf {{file.jar}} *`

- Unzip .jar/.war file to the current directory:

`jar -xvf {{file.jar}}`

- List a .jar/.war file content:

`jar tf {{path/to/file.jar}}`

- List a .jar/.war file content with verbose output:

`jar tvf {{path/to/file.jar}}`

## 中文

> Java 应用程序 / 类库打包程序。
> 更多信息：<https://docs.oracle.com/javase/tutorial/deployment/jar/basicsindex.html>.

- 将当前目录中的所有文件递归归档到 `.jar` 文件中：

`jar cf {{file.jar}} *`

- 将 `.jar` / `.war` 文件解压缩到当前目录：

`jar -xvf {{file.jar}}`

- 列出 `.jar` / `.war` 文件内容：

`jar tf {{path/to/file.jar}}`

- 列出带有详细输出的 `.jar` / `.war` 文件内容：

`jar tvf {{path/to/file.jar}}`
