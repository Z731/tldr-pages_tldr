# yq

## English introduction

> A lightweight and portable command-line YAML processor.
> More information: <https://mikefarah.gitbook.io/yq/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Output a YAML file, in pretty-print format (v4+):

`yq eval {{path/to/file.yaml}}`

- EN (no matching Chinese example): Output a YAML file, in pretty-print format (v3):

`yq read {{path/to/file.yaml}} --colors`

- EN (no matching Chinese example): Output the first element in a YAML file that contains only an array (v4+):

`yq eval '.[0]' {{path/to/file.yaml}}`

- EN (no matching Chinese example): Output the first element in a YAML file that contains only an array (v3):

`yq read {{path/to/file.yaml}} '[0]'`

- EN (no matching Chinese example): Set (or overwrite) a key to a value in a file (v4+):

`yq eval '.{{key}} = "{{value}}"' --inplace {{path/to/file.yaml}}`

- EN (no matching Chinese example): Set (or overwrite) a key to a value in a file (v3):

`yq write --inplace {{path/to/file.yaml}} '{{key}}' '{{value}}'`

- EN (no matching Chinese example): Merge two files and print to `stdout` (v4+):

`yq eval-all 'select(filename == "{{path/to/file1.yaml}}") * select(filename == "{{path/to/file2.yaml}}")' {{path/to/file1.yaml}} {{path/to/file2.yaml}}`

- EN (no matching Chinese example): Merge two files and print to `stdout` (v3):

`yq merge {{path/to/file1.yaml}} {{path/to/file2.yaml}} --colors`
