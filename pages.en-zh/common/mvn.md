# mvn

## English introduction

> Apache Maven.
> Tool for building and managing Java-based projects.
> More information: <https://maven.apache.org>.

## 中文介绍

> Apache Maven.
> 用于构建和管理基于 Java 的项目的工具。
> 更多信息：<https://maven.apache.org>.

## Command examples

- EN: Compile a project:

`mvn compile`

- 中文：编译项目：

`mvn compile`

- EN: Compile and package the compiled code in its distributable format, such as a `jar`:

`mvn package`

- 中文：将编译后的代码打包成可分发格式，比如 `jar`：

`mvn package`

- EN: Compile and package, skipping unit tests:

`mvn package -DskipTests`

- 中文：编译和打包，跳过单元测试：

`mvn package -DskipTests`

- EN: Install the built package in local maven repository. (This will invoke the compile and package commands too):

`mvn install`

- 中文：在本地 maven 存储库中安装构建的包（这也会调用 compile 和 package 命令）：

`mvn install`

- EN: Delete build artifacts from the target directory:

`mvn clean`

- 中文：从目标目录中删除构建工件，通常用来清理之前的编译结果：

`mvn clean`

- EN: Do a clean and then invoke the package phase:

`mvn clean package`

- 中文：执行清理操作，然后进行编译打包：

`mvn clean package`

- EN: Clean and then package the code with a given build profile:

`mvn clean -P{{profile}} package`

- 中文：执行清理操作并使用给定的构建配置打包代码，比如 `profileId` 如果有 dev、test、pro，可以指定其中一个 `profileId` 用来选择具体执行环境：

`mvn clean -P{{profileId}} package`

- EN: Run a class with a main method:

`mvn exec:java -Dexec.mainClass="{{com.example.Main}}" -Dexec.args="{{arg1 arg2}}"`

- 中文：使用 main 方法运行一个类：

`mvn exec:java -Dexec.mainClass="{{com.example.Main}}" -Dexec.args="{{参数1 参数2}}"`
