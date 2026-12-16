# rpmspec

## English introduction

> Query a RPM spec file.
> More information: <https://manned.org/rpmspec>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List binary packages which would be generated from a rpm spec file:

`rpmspec --query {{path/to/rpm.spec}}`

- EN (no matching Chinese example): List all options for `--queryformat`:

`rpmspec --querytags`

- EN (no matching Chinese example): Get summary information for single binary packages generated from a rpm spec file:

`rpmspec --query --queryformat "{{%{name}: %{summary}\n}}" {{path/to/rpm.spec}}`

- EN (no matching Chinese example): Get the source package which would be generated from a rpm spec file:

`rpmspec --query --srpm {{path/to/rpm.spec}}`

- EN (no matching Chinese example): Parse a rpm spec file to `stdout`:

`rpmspec --parse {{path/to/rpm.spec}}`
