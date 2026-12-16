# jarsigner

## English introduction

> Sign and verify Java archive (JAR) files.
> More information: <https://docs.oracle.com/javase/9/tools/jarsigner.htm>.

## 中文介绍

> 签名并验证 Java 存档（JAR）文件。
> 更多信息：<https://docs.oracle.com/javase/9/tools/jarsigner.htm>.

## Command examples

- EN: Sign a JAR file:

`jarsigner {{path/to/file.jar}} {{keystore_alias}}`

- 中文：签名一个 `JAR` 文件：

`jarsigner {{path/to/file.jar}} {{keystore_alias}}`

- EN: Sign a JAR file with a specific algorithm:

`jarsigner -sigalg {{algorithm}} {{path/to/file.jar}} {{keystore_alias}}`

- 中文：使用特定算法对 `JAR` 文件进行签名：

`jarsigner -sigalg {{algorithm}} {{path/to/file.jar}} {{keystore_alias}}`

- EN: Verify the signature of a JAR file:

`jarsigner -verify {{path/to/file.jar}}`

- 中文：验证 `JAR` 文件的签名：

`jarsigner -verify {{path/to/file.jar}}`
