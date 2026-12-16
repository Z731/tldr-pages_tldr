# uncrustify

## English introduction

> C, C++, C#, D, Java and Pawn source code formatter.
> More information: <https://github.com/uncrustify/uncrustify>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Format a single file:

`uncrustify -f {{path/to/file.cpp}} -o {{path/to/output.cpp}}`

- EN (no matching Chinese example): Read filenames from `stdin`, and take backups before writing output back to the original filepaths:

`find . -name "*.cpp" | uncrustify -F - --replace`

- EN (no matching Chinese example): Don't make backups (useful if files are under version control):

`find . -name "*.cpp" | uncrustify -F - --no-backup`

- EN (no matching Chinese example): Use a custom configuration file and write the result to `stdout`:

`uncrustify -c {{path/to/uncrustify.cfg}} -f {{path/to/file.cpp}}`

- EN (no matching Chinese example): Explicitly set a configuration variable's value:

`uncrustify --set {{option}}={{value}}`

- EN (no matching Chinese example): Generate a new configuration file:

`uncrustify --update-config -o {{path/to/new.cfg}}`
