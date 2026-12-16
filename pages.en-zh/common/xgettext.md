# xgettext

## English introduction

> Extract gettext strings from code files.
> More information: <https://www.gnu.org/software/gettext/manual/html_node/xgettext-Invocation.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Scan file and output strings to `messages.po`:

`xgettext {{path/to/input_file}}`

- EN (no matching Chinese example): Use a different output filename:

`xgettext --output {{path/to/output_file}} {{path/to/input_file}}`

- EN (no matching Chinese example): Append new strings to an existing file:

`xgettext --join-existing --output {{path/to/output_file}} {{path/to/input_file}}`

- EN (no matching Chinese example): Don't add a header containing metadata to the output file:

`xgettext --omit-header {{path/to/input_file}}`
