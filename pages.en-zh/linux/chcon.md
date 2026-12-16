# chcon

## English introduction

> Change SELinux security context of a file or files/directories.
> More information: <https://www.gnu.org/software/coreutils/chcon>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): View security context of a file:

`ls -lZ {{path/to/file}}`

- EN (no matching Chinese example): Change the security context of a target file, using a reference file:

`chcon --reference={{reference_file}} {{target_file}}`

- EN (no matching Chinese example): Change the full SELinux security context of a file:

`chcon {{user}}:{{role}}:{{type}}:{{range/level}} {{filename}}`

- EN (no matching Chinese example): Change only the user part of SELinux security context:

`chcon -u {{user}} {{filename}}`

- EN (no matching Chinese example): Change only the role part of SELinux security context:

`chcon -r {{role}} {{filename}}`

- EN (no matching Chinese example): Change only the type part of SELinux security context:

`chcon -t {{type}} {{filename}}`

- EN (no matching Chinese example): Change only the range/level part of SELinux security context:

`chcon -l {{range/level}} {{filename}}`
