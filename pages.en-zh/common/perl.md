# perl

## English introduction

> The Perl 5 language interpreter.
> More information: <https://www.perl.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Parse and execute a Perl script:

`perl {{script.pl}}`

- EN (no matching Chinese example): Check syntax errors on a Perl script:

`perl -c {{script.pl}}`

- EN (no matching Chinese example): Parse and execute a Perl statement:

`perl -e {{perl_statement}}`

- EN (no matching Chinese example): Run a Perl script in debug mode, using `perldebug`:

`perl -d {{script.pl}}`

- EN (no matching Chinese example): Edit all file lines [i]n-place with a specific replacement [e]xpression, saving a backup with a new extension:

`perl -p -i'.{{extension}}' -e 's/{{regular_expression}}/{{replacement}}/g' {{path/to/file}}`

- EN (no matching Chinese example): Run a multi-line replacement [e]xpression on a file, and save the result in a specific file:

`perl -p -e 's/{{foo\nbar}}/{{foobar}}/g' {{path/to/input_file}} > {{path/to/output_file}}`

- EN (no matching Chinese example): Run a regular [e]xpression on `stdin`, printing matching [l]ines:

`cat {{path/to/file}} | perl -n -l -e 'print if /{{regular_expression}}/'`

- EN (no matching Chinese example): Run a regular [e]xpression on `stdin`, printing only the first capture group for each matching [l]ine:

`cat {{path/to/file}} | perl -n -l -e 'print $1 if /{{before}}({{regular_expression}}){{after}}/'`
