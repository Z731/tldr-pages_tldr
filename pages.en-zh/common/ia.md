# ia

## English introduction

> Command-line tool to interact with `archive.org`.
> More information: <https://archive.org/services/docs/api/internetarchive/cli.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Configure `ia` with API keys (some functions won't work without this step):

`ia configure`

- EN (no matching Chinese example): Upload one or more items to `archive.org`:

`ia upload {{identifier}} {{path/to/file}} --metadata="{{mediatype:data}}" --metadata="{{title:example}}"`

- EN (no matching Chinese example): Download one or more items from `archive.org`:

`ia download {{item}}`

- EN (no matching Chinese example): Delete one or more items from `archive.org`:

`ia delete {{identifier}} {{file}}`

- EN (no matching Chinese example): Search on `archive.org`, returning results as JSON:

`ia search '{{subject:"subject" collection:collection}}'`
