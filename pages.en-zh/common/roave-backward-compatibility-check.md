# roave-backward-compatibility-check

## English introduction

> A tool that can be used to verify backward compatibility breaks between two versions of a PHP library.
> More information: <https://github.com/Roave/BackwardCompatibilityCheck>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check for breaking changes since the last tag:

`roave-backward-compatibility-check`

- EN (no matching Chinese example): Check for breaking changes since a specific tag:

`roave-backward-compatibility-check --from={{git_reference}}`

- EN (no matching Chinese example): Check for breaking changes between the last tag and a specific reference:

`roave-backward-compatibility-check --to={{git_reference}}`

- EN (no matching Chinese example): Check for breaking changes and output to Markdown:

`roave-backward-compatibility-check --format=markdown > {{results.md}}`
