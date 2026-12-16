# phan

## English introduction

> A static analysis tool for PHP.
> More information: <https://github.com/phan/phan>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a `.phan/config.php` in the current directory:

`phan --init`

- EN (no matching Chinese example): Generate a Phan configuration file using a specific level (1 being strictest to 5 being the least strict):

`phan --init --init-level {{level}}`

- EN (no matching Chinese example): Analyze the current directory:

`phan`

- EN (no matching Chinese example): Analyze one or more directories:

`phan --directory {{path/to/directory}} --directory {{path/to/another_directory}}`

- EN (no matching Chinese example): Specify a config file (defaults to `.phan/config.php`):

`phan --config-file {{path/to/config.php}}`

- EN (no matching Chinese example): Specify the output mode:

`phan --output-mode {{text|verbose|json|csv|codeclimate|checkstyle|pylint|html}}`

- EN (no matching Chinese example): Specify the number of parallel processes:

`phan --processes {{number_of_processes}}`
