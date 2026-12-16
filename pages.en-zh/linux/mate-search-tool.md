# mate-search-tool

## English introduction

> Search files in MATE desktop environment.
> More information: <https://manned.org/mate-search-tool>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search files containing a specific string in their name in a specific directory:

`mate-search-tool --named={{string}} --path={{path/to/directory}}`

- EN (no matching Chinese example): Search files without waiting a user confirmation:

`mate-search-tool --start --named={{string}} --path={{path/to/directory}}`

- EN (no matching Chinese example): Search files with name matching a specific regular expression:

`mate-search-tool --start --regex={{string}} --path={{path/to/directory}}`

- EN (no matching Chinese example): Set a sorting order in search results:

`mate-search-tool --start --named={{string}} --path={{path/to/directory}} --sortby={{name|folder|size|type|date}}`

- EN (no matching Chinese example): Set a descending sorting order:

`mate-search-tool --start --named={{string}} --path={{path/to/directory}} --descending`

- EN (no matching Chinese example): Search files owned by a specific user/group:

`mate-search-tool --start --{{user|group}}={{value}} --path={{path/to/directory}}`
