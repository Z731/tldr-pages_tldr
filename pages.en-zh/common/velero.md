# velero

## English introduction

> Backup and migrate Kubernetes applications and their persistent volumes.
> More information: <https://github.com/heptio/velero>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a backup containing all resources:

`velero backup create {{backup_name}}`

- EN (no matching Chinese example): List all backups:

`velero backup get`

- EN (no matching Chinese example): Delete a backup:

`velero backup delete {{backup_name}}`

- EN (no matching Chinese example): Create a weekly backup, each living for 90 days (2160 hours):

`velero schedule create {{schedule_name}} --schedules="{{@every 7d}}" --ttl {{2160h0m0s}}`

- EN (no matching Chinese example): Create a restore from the latest successful backup triggered by specific schedule:

`velero restore create --from-schedule {{schedule_name}}`
