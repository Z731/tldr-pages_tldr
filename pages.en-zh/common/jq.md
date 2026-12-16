# jq

## English introduction

> A command-line JSON processor that uses a domain-specific language.
> More information: <https://stedolan.github.io/jq/manual/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute a specific expression (print a colored and formatted json):

`{{cat path/to/file.json}} | jq '.'`

- EN (no matching Chinese example): Execute a specific script:

`{{cat path/to/file.json}} | jq --from-file {{path/to/script.jq}}`

- EN (no matching Chinese example): Pass specific arguments:

`{{cat path/to/file.json}} | jq {{--arg "name1" "value1" --arg "name2" "value2" ...}} '{{. + $ARGS.named}}'`

- EN (no matching Chinese example): Print specific keys:

`{{cat path/to/file.json}} | jq '{{.key1, .key2, ...}}'`

- EN (no matching Chinese example): Print specific array items:

`{{cat path/to/file.json}} | jq '{{.[index1], .[index2], ...}}'`

- EN (no matching Chinese example): Print all array items/object keys:

`{{cat path/to/file.json}} | jq '.[]'`

- EN (no matching Chinese example): Add/remove specific keys:

`{{cat path/to/file.json}} | jq '. {{+|-}} {{{"key1": "value1", "key2": "value2", ...}}}'`
