# drupal-check

## English introduction

> Check Drupal PHP code for deprecations.
> More information: <https://github.com/mglaman/drupal-check>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check the code in a specific directory for deprecations:

`drupal-check {{path/to/directory}}`

- EN (no matching Chinese example): Check the code excluding a comma-separated list of directories:

`drupal-check --exclude-dir {{path/to/excluded_directory}},{{path/to/excluded_files/*.php}} {{path/to/directory}}`

- EN (no matching Chinese example): Don't show a progress bar:

`drupal-check --no-progress {{path/to/directory}}`

- EN (no matching Chinese example): Perform static analysis to detect bad coding practices:

`drupal-check --analysis {{path/to/directory}}`
