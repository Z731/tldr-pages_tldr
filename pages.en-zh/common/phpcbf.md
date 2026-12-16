# phpcbf

## English introduction

> Fix violations detected by phpcs.
> More information: <https://github.com/squizlabs/PHP_CodeSniffer>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Fix issues in the specified directory (defaults to the PEAR standard):

`phpcbf {{path/to/directory}}`

- EN (no matching Chinese example): Display a list of installed coding standards:

`phpcbf -i`

- EN (no matching Chinese example): Specify a coding standard to validate against:

`phpcbf {{path/to/directory}} --standard {{standard}}`

- EN (no matching Chinese example): Specify comma-separated file extensions to include when sniffing:

`phpcbf {{path/to/directory}} --extensions {{file_extension(s)}}`

- EN (no matching Chinese example): A comma-separated list of files to load before processing:

`phpcbf {{path/to/directory}} --bootstrap {{file(s)}}`

- EN (no matching Chinese example): Don't recurse into subdirectories:

`phpcbf {{path/to/directory}} -l`
