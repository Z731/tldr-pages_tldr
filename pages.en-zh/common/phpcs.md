# phpcs

## English introduction

> Tokenize PHP, JavaScript and CSS files to detect violations of a defined set of coding standards.
> More information: <https://github.com/squizlabs/PHP_CodeSniffer>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Sniff the specified directory for issues (defaults to the PEAR standard):

`phpcs {{path/to/directory}}`

- EN (no matching Chinese example): Display a list of installed coding standards:

`phpcs -i`

- EN (no matching Chinese example): Specify a coding standard to validate against:

`phpcs {{path/to/directory}} --standard {{standard}}`

- EN (no matching Chinese example): Specify comma-separated file extensions to include when sniffing:

`phpcs {{path/to/directory}} --extensions {{file_extension(s)}}`

- EN (no matching Chinese example): Specify the format of the output report (e.g. `full`, `xml`, `json`, `summary`):

`phpcs {{path/to/directory}} --report {{format}}`

- EN (no matching Chinese example): Set config variables to be used during the process:

`phpcs {{path/to/directory}} --config-set {{key}} {{value}}`

- EN (no matching Chinese example): A comma-separated list of files to load before processing:

`phpcs {{path/to/directory}} --bootstrap {{file(s)}}`

- EN (no matching Chinese example): Don't recurse into subdirectories:

`phpcs {{path/to/directory}} -l`
