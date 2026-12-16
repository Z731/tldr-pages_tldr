# sdcv

## English introduction

> StarDict, a command-line dictionary client.
> Dictionaries are provided separately from the client.
> More information: <https://manned.org/sdcv>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start sdcv interactively:

`sdcv`

- EN (no matching Chinese example): List installed dictionaries:

`sdcv --list-dicts`

- EN (no matching Chinese example): Display a definition from a specific dictionary:

`sdcv --use-dict {{dictionary_name}} {{search_term}}`

- EN (no matching Chinese example): Look up a definition with a fuzzy search:

`sdcv {{search_term}}`

- EN (no matching Chinese example): Look up a definition with an exact search:

`sdcv --exact-search {{search_term}}`

- EN (no matching Chinese example): Look up a definition and format the output as JSON:

`sdcv --json {{search_term}}`

- EN (no matching Chinese example): Search for dictionaries in a specific directory:

`sdcv --data-dir {{path/to/directory}} {{search_term}}`
