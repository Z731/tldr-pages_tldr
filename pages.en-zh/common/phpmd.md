# phpmd

## English introduction

> A PHP mess detector that checks for common potential problems.
> More information: <https://github.com/phpmd/phpmd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a list of available rulesets and formats:

`phpmd`

- EN (no matching Chinese example): Scan a file or directory for problems using comma-separated rulesets:

`phpmd {{path/to/file_or_directory}} {{xml|text|html}} {{rulesets}}`

- EN (no matching Chinese example): Specify the minimum priority threshold for rules:

`phpmd {{path/to/file_or_directory}} {{xml|text|html}} {{rulesets}} --minimumpriority {{priority}}`

- EN (no matching Chinese example): Include only the specified extensions in analysis:

`phpmd {{path/to/file_or_directory}} {{xml|text|html}} {{rulesets}} --suffixes {{extensions}}`

- EN (no matching Chinese example): Exclude the specified comma-separated directories:

`phpmd {{path/to/file_or_directory}} {{xml|text|html}} {{rulesets}} --exclude {{directory_patterns}}`

- EN (no matching Chinese example): Output the results to a file instead of `stdout`:

`phpmd {{path/to/file_or_directory}} {{xml|text|html}} {{rulesets}} --reportfile {{path/to/report_file}}`

- EN (no matching Chinese example): Ignore the use of warning-suppressive PHPDoc comments:

`phpmd {{path/to/file_or_directory}} {{xml|text|html}} {{rulesets}} --strict`
