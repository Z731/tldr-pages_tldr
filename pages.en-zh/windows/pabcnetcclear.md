# pabcnetcclear

## English introduction

> Preprocess and compile PascalABC.NET source files.
> More information: <https://pascalabc.net>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile the specified source file into an executable with the same name:

`pabcnetcclear {{path/to/source_file.pas}}`

- EN (no matching Chinese example): Compile the specified source file into an executable with the specified name:

`pabcnetcclear /Output:{{path/to/file.exe}} {{path/to/source_file.pas}}`

- EN (no matching Chinese example): Compile the specified source file into an executable with the same name along with/without debug information:

`pabcnetcclear /Debug:{{0|1}} {{path/to/source_file.pas}}`

- EN (no matching Chinese example): Allow units to be searched in the specified path while compiling the source file into an executable with the same name:

`pabcnetcclear /SearchDir:{{path/to/dir}} {{path/to/source_file.pas}}`

- EN (no matching Chinese example): Compile the specified source file into an executable, defining a symbol:

`pabcnetcclear /Define:{{symbol}} {{path/to/source_file.pas}}`
