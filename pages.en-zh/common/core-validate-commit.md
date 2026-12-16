# core-validate-commit

## English introduction

> Validate commit messages for Node.js core.
> More information: <https://github.com/nodejs/core-validate-commit>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Validate the current commit:

`core-validate-commit`

- EN (no matching Chinese example): Validate a specific commit:

`core-validate-commit {{commit_hash}}`

- EN (no matching Chinese example): Validate a range of commits:

`git rev-list {{commit_hash}}..HEAD | xargs core-validate-commit`

- EN (no matching Chinese example): List all validation rules:

`core-validate-commit --list`

- EN (no matching Chinese example): List all valid Node.js subsystems:

`core-validate-commit --list-subsystem`

- EN (no matching Chinese example): Validate the current commit formatting the output in tap format:

`core-validate-commit --tap`

- EN (no matching Chinese example): Display help:

`core-validate-commit --help`
