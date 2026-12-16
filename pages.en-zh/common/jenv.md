# jenv

## English introduction

> Command-line tool to manage the "JAVA_HOME" environment variable.
> More information: <https://www.jenv.be/>.

## 中文介绍

> 管理”JAVA_HOME“环境变量的命令行工具。
> 更多信息：<https://www.jenv.be/>.

## Command examples

- EN: Add a Java version to jEnv:

`jenv add {{path/to/jdk_home}}`

- 中文：向 jEnv 添加一个 Java 版本：

`jenv add {{Java Home 路径}}`

- EN: Display the current JDK version used:

`jenv version`

- 中文：显示当前使用的 JDK 版本：

`jenv version`

- EN: Display all managed JDKs:

`jenv versions`

- 中文：显示所有托管的 JDK：

`jenv versions`

- EN: Set the global JDK version:

`jenv global {{java_version}}`

- 中文：设置全局JDK版本：

`jenv global {{Java 版本}}`

- EN: Set the JDK version for the current shell session:

`jenv shell {{java_version}}`

- 中文：设置当前 shell 会话的 JDK 版本：

`jenv shell {{Java 版本}}`

- EN: Enable a jEnv plugin:

`jenv enable-plugin {{plugin_name}}`

- 中文：启用 jEnv 插件：

`jenv enable-plugin {{插件名称}}`
