# spctl

## English introduction

> Manage the security assessment policy subsystem.
> Utility for managing Gatekeeper in macOS.
> More information: <https://www.unix.com/man-page/osx/8/SPCTL/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Turn off Gatekeeper:

`spctl --master-disable`

- EN (no matching Chinese example): Add a rule to allow an application to run (labeling of rule is optional):

`spctl --add --label {{rule_name}} {{path/to/file}}`

- EN (no matching Chinese example): Turn on Gatekeeper:

`spctl --master-enable`

- EN (no matching Chinese example): List all rules on the system:

`spctl --list`
