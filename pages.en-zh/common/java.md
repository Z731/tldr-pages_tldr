# java

## English introduction

> Java application launcher.
> More information: <https://docs.oracle.com/en/java/javase/19/docs/specs/man/java.html>.

## 中文介绍

> Java 程序启动器。
> 更多信息：<https://docs.oracle.com/en/java/javase/19/docs/specs/man/java.html>.

## Command examples

- EN: Execute a java `.class` file that contains a main method by using just the class name:

`java {{classname}}`

- 中文：通过提供类名称运行一个含有 main 函数的 java .class 程序：

`java {{类名称}}`

- EN (no matching Chinese example): Execute a java program and use additional third-party or user-defined classes:

`java -classpath {{path/to/classes1}}:{{path/to/classes2}}:. {{classname}}`

- EN: Execute a `.jar` program:

`java -jar {{filename.jar}}`

- 中文：运行一个 .jar 程序：

`java -jar {{文件名.jar}}`

- EN: Execute a `.jar` program with debug waiting to connect on port 5005:

`java -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=*:5005 -jar {{filename.jar}}`

- 中文：运行一个 .jar 程序并且在端口 5005 等待调试器：

`java -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=*:5005 -jar {{文件名.jar}}`

- EN: Display JDK, JRE and HotSpot versions:

`java -version`

- 中文：显示 JDK, JRE 和 HotSpot 的版本：

`java -version`

- EN: Display usage information for the java command:

`java -help`

- 中文：显示详细的帮助：

`java -help`
