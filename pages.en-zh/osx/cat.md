# cat

## English introduction

> Print and concatenate files.
> More information: <https://keith.github.io/xcode-man-pages/cat.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print the contents of a file to the standard output:

`cat {{path/to/file}}`

- EN (no matching Chinese example): Concatenate several files into an output file:

`cat {{path/to/file1 path/to/file2 ...}} > {{path/to/output_file}}`

- EN (no matching Chinese example): Append several files to an output file:

`cat {{path/to/file1 path/to/file2 ...}} >> {{path/to/output_file}}`

- EN (no matching Chinese example): Copy the contents of a file into an output file without buffering:

`cat -u {{/dev/tty12}} > {{/dev/tty13}}`

- EN (no matching Chinese example): Write `stdin` to a file:

`cat - > {{path/to/file}}`

- EN (no matching Chinese example): Number all output lines:

`cat -n {{path/to/file}}`

- EN (no matching Chinese example): Display non-printable and whitespace characters (with `M-` prefix if non-ASCII):

`cat -v -t -e {{path/to/file}}`
