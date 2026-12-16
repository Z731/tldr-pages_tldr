# pygmentize

## English introduction

> Python-based syntax highlighter.
> More information: <https://pygments.org/docs/cmdline/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Highlight file syntax and print to standard output (language is inferred from the file extension):

`pygmentize {{file.py}}`

- EN (no matching Chinese example): Explicitly set the language for syntax highlighting:

`pygmentize -l {{javascript}} {{input_file}}`

- EN (no matching Chinese example): List available lexers (processors for input languages):

`pygmentize -L lexers`

- EN (no matching Chinese example): Save output to a file in HTML format:

`pygmentize -f html -o {{output_file.html}} {{input_file.py}}`

- EN (no matching Chinese example): List available output formats:

`pygmentize -L formatters`

- EN (no matching Chinese example): Output an HTML file, with additional formatter options (full page, with line numbers):

`pygmentize -f html -O "full,linenos=True" -o {{output_file.html}} {{input_file}}`
