# php-coveralls

## English introduction

> A PHP client for Coveralls.
> More information: <https://php-coveralls.github.io/php-coveralls>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send coverage information to Coveralls:

`php-coveralls`

- EN (no matching Chinese example): Send coverage information to Coveralls for a specific directory:

`php-coveralls --root_dir {{path/to/directory}}`

- EN (no matching Chinese example): Send coverage information to Coveralls with a specific config:

`php-coveralls --config {{path/to/.coveralls.yml}}`

- EN (no matching Chinese example): Send coverage information to Coveralls with verbose output:

`php-coveralls --verbose`

- EN (no matching Chinese example): Send coverage information to Coveralls excluding source files with no executable statements:

`php-coveralls --exclude-no-stmt`

- EN (no matching Chinese example): Send coverage information to Coveralls with a specific environment name:

`php-coveralls --env {{test|dev|prod}}`

- EN (no matching Chinese example): Specify multiple Coverage Clover XML files to upload:

`php-coveralls --coverage_clover {{path/to/first_clover.xml}} --coverage_clover {{path/to/second_clover.xml}}`

- EN (no matching Chinese example): Output the JSON that will be sent to Coveralls to a specific file:

`php-coveralls --json_path {{path/to/coveralls-upload.json}}`
