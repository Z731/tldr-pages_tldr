# babel

## English introduction

> A transpiler which converts code from JavaScript ES6/ES7 syntax to ES5 syntax.
> More information: <https://babeljs.io/>.

## 中文介绍

> 一款 JavaScript 的编译器，将下一代 ES 语法转换为兼容语法。
> 更多信息：<https://babeljs.io/>.

## Command examples

- EN: Transpile a specified input file and output to `stdout`:

`babel {{path/to/file}}`

- 中文：转编译指定文件到标准输出：

`babel {{路径/到/文件}}`

- EN: Transpile a specified input file and output to a specific file:

`babel {{path/to/input_file}} --out-file {{path/to/output_file}}`

- 中文：转编译指定文件，输入为特定文件：

`babel {{路径/到/输入文件}} --out-file {{路径/到/输出文件}}`

- EN: Transpile the input file every time it is changed:

`babel {{path/to/input_file}} --watch`

- 中文：监听文件变动触发转编译：

`babel {{路径/到/输入文件}} --watch`

- EN: Transpile a whole directory of files:

`babel {{path/to/input_directory}}`

- 中文：转编译整个目录下的 js 文件：

`babel {{路径/到/输入文件目录}}`

- EN: Ignore specified comma-separated files in a directory:

`babel {{path/to/input_directory}} --ignore {{ignored_files}}`

- 中文：跳过指定目录下指定文件的编译（多文件使用英文逗号“,”分隔）：

`babel {{路径/到/输入文件目录}} --ignore {{被忽略文件}}`

- EN: Transpile and output as minified JavaScript:

`babel {{path/to/input_file}} --minified`

- 中文：转编译后，执行压缩：

`babel {{路径/到/输入文件}} --minified`

- EN: Choose a set of presets for output formatting:

`babel {{path/to/input_file}} --presets {{presets}}`

- 中文：使用预设值：

`babel {{路径/到/输入文件}} --presets {{预设项}}`

- EN: Output all available options:

`babel --help`

- 中文：输出所有可用的选项：

`babel --help`
