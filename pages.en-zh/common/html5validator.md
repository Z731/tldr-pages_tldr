# html5validator

## English introduction

> A command-line tool for testing HTML5 validity.
> More information: <https://github.com/svenkreiss/html5validator>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Validate a specific file:

`html5validator {{path/to/file}}`

- EN (no matching Chinese example): Validate all HTML files in a specific directory:

`html5validator --root {{path/to/directory}}`

- EN (no matching Chinese example): Show warnings as well as errors:

`html5validator --show-warnings {{path/to/file}}`

- EN (no matching Chinese example): Match multiple files using a glob pattern:

`html5validator --root {{path/to/directory}} --match "{{*.html *.php}}"`

- EN (no matching Chinese example): Ignore specific directory names:

`html5validator --root {{path/to/directory}} --blacklist "{{node_modules vendor}}"`

- EN (no matching Chinese example): Output the results in a specific format:

`html5validator --format {{gnu|xml|json|text}} {{path/to/file}}`

- EN (no matching Chinese example): Output the log at a specific verbosity level:

`html5validator --root {{path/to/directory}} --log {{debug|info|warning}}`
