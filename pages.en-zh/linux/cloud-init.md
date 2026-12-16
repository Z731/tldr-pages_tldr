# cloud-init

## English introduction

> Command line tool for managing cloud instance initialization.
> More information: <https://cloudinit.readthedocs.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the status of the most recent cloud-init run:

`cloud-init status`

- EN (no matching Chinese example): Wait for cloud-init to finish running and then report status:

`cloud-init status --wait`

- EN (no matching Chinese example): List available top-level metadata keys to query:

`cloud-init query --list-keys`

- EN (no matching Chinese example): Query cached instance metadata for data:

`cloud-init query {{dot_delimited_variable_path}}`

- EN (no matching Chinese example): Clean logs and artifacts to allow cloud-init to rerun:

`cloud-init clean`
