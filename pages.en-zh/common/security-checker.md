# security-checker

## English introduction

> Check if a PHP application uses dependencies with known security vulnerabilities.
> More information: <https://github.com/sensiolabs/security-checker>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Look for security issues in the project dependencies (based on the `composer.lock` file in the current directory):

`security-checker security:check`

- EN (no matching Chinese example): Use a specific `composer.lock` file:

`security-checker security:check {{path/to/composer.lock}}`

- EN (no matching Chinese example): Return results as a JSON object:

`security-checker security:check --format=json`
