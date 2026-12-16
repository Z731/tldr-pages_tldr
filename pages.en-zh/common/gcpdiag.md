# gcpdiag

## English introduction

> Google Cloud Platform troubleshooting and diagnostics tool.
> Run in a docker container or in GCP Cloudshell.
> More information: <https://github.com/GoogleCloudPlatform/gcpdiag>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run `gcpdiag` on your project, returning all rules:

`gcpdiag lint --project={{gcp_project_id}}`

- EN (no matching Chinese example): Hide rules that are ok:

`gcpdiag lint --project={{gcp_project_id}} --hide-ok`

- EN (no matching Chinese example): Authenticate using a service account private key file:

`gcpdiag lint --project={{gcp_project_id}} --auth-key {{path/to/private_key}}`

- EN (no matching Chinese example): Search logs and metrics from a number of days back (default: 3 days):

`gcpdiag lint --project={{gcp_project_id}} --within-days {{number}}`

- EN (no matching Chinese example): Display help:

`gcpdiag lint --help`
