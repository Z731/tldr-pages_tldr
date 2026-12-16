# rpmbuild

## English introduction

> RPM Package Build tool.
> More information: <https://docs.fedoraproject.org/en-US/quick-docs/creating-rpm-packages/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Build binary and source packages:

`rpmbuild -ba {{path/to/spec_file}}`

- EN (no matching Chinese example): Build a binary package without source package:

`rpmbuild -bb {{path/to/spec_file}}`

- EN (no matching Chinese example): Specify additional variables when building a package:

`rpmbuild -bb {{path/to/spec_file}} --define "{{variable1}} {{value1}}" --define "{{variable2}} {{value2}}"`
