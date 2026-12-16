# protoc

## English introduction

> Parse Google Protobuf `.proto` files and generate output in the specified language.
> More information: <https://developers.google.com/protocol-buffers>.

## 中文介绍

> 解析 Google Protobuf `.proto` 文件并生成指定语言的输出。
> 更多信息：<https://developers.google.com/protocol-buffers>.

## Command examples

- EN: Generate Python code from a `.proto` file:

`protoc --python_out={{path/to/output_directory}} {{input_file.proto}}`

- 中文：从 `.proto` 文件生成 Python 代码：

`protoc --python_out={{路径/到/输出目录}} {{输入文件.proto}}`

- EN: Generate Java code from a `.proto` file that imports other `.proto` files:

`protoc --java_out={{path/to/output_directory}} --proto_path={{path/to/import_search_path}} {{input_file.proto}}`

- 中文：从一个导入其他 `.proto` 文件的 `.proto` 文件生成 Java 代码:

`protoc --java_out={{路径/到/输出目录}} --proto_path={{路径/到/导入搜索路径}} {{输入文件.proto}}`

- EN: Generate code for multiple languages:

`protoc --csharp_out={{path/to/c#_output_directory}} --js_out={{path/to/js_output_directory}} {{input_file.proto}}`

- 中文：生成多种语言的代码：

`protoc --csharp_out={{路径/到/c#_输出目录}} --js_out={{路径/到/js_输出目录}} {{输入文件.proto}}`
