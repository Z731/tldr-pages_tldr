# javac

## English introduction

> Java application compiler.
> More information: <https://docs.oracle.com/en/java/javase/19/docs/specs/man/javac.html>.

## 中文介绍

> Java 程序编译器。
> 更多信息：<https://docs.oracle.com/en/java/javase/19/docs/specs/man/javac.html>.

## Command examples

- EN: Compile a `.java` file:

`javac {{file.java}}`

- 中文：编译一个 `.java` 文件：

`javac {{文件名.java}}`

- EN: Compile several `.java` files:

`javac {{file1.java}} {{file2.java}} {{file3.java}}`

- 中文：编译多个 `.java` 文件：

`javac {{文件名1.java}} {{文件名2.java}} {{文件名3.java}}`

- EN: Compile all `.java` files in current directory:

`javac {{*.java}}`

- 中文：编译当前目录内所有 `.java` 文件：

`javac {{*.java}}`

- EN: Compile a `.java` file and place the resulting class file in a specific directory:

`javac -d {{path/to/directory}} {{file.java}}`

- 中文：编译一个 `.java` 文件并将生成的 class 字节码文件放入一个指定目录：

`javac -d {{路径/到/目录}} {{文件名.java}}`
