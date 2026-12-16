# vale

## English introduction

> Extensible style checker that supports multiple markup formats, such as Markdown and AsciiDoc.
> More information: <https://vale.sh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check the style of a file:

`vale {{path/to/file}}`

- EN (no matching Chinese example): Check the style of a file with a specified configuration:

`vale --config='{{path/to/.vale.ini}}' {{path/to/file}}`

- EN (no matching Chinese example): Output the results in JSON format:

`vale --output=JSON {{path/to/file}}`

- EN (no matching Chinese example): Check style issues at the specific severity and higher:

`vale --minAlertLeve={{suggestion|warning|error}} {{path/to/file}}`

- EN (no matching Chinese example): Check the style from `stdin`, specifying markup format:

`cat {{file.md}} | vale --ext=.md`

- EN (no matching Chinese example): List the current configuration:

`vale ls-config`
