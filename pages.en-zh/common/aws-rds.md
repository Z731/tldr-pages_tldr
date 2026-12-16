# aws rds

## English introduction

> CLI for AWS Relational Database Service.
> Create and manage relational databases.
> More information: <https://awscli.amazonaws.com/v2/documentation/api/latest/reference/rds/index.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show help for specific RDS subcommand:

`aws rds {{subcommand}} help`

- EN (no matching Chinese example): Stop instance:

`aws rds stop-db-instance --db-instance-identifier {{instance_identifier}}`

- EN (no matching Chinese example): Start instance:

`aws rds start-db-instance --db-instance-identifier {{instance_identifier}}`

- EN (no matching Chinese example): Modify an RDS instance:

`aws rds modify-db-instance --db-instance-identifier {{instance_identifier}} {{parameters}} --apply-immediately`

- EN (no matching Chinese example): Apply updates to an RDS instance:

`aws rds apply-pending-maintenance-action --resource-identifier {{database_arn}} --apply-action {{system-update}} --opt-in-type {{immediate}}`

- EN (no matching Chinese example): Change an instance identifier:

`aws rds modify-db-instance --db-instance-identifier {{old_instance_identifier}} --new-db-instance-identifier {{new_instance_identifier}}`

- EN (no matching Chinese example): Reboot an instance:

`aws rds reboot-db-instance --db-instance-identifier {{instance_identifier}}`

- EN (no matching Chinese example): Delete an instance:

`aws rds delete-db-instance --db-instance-identifier {{instance_identifier}} --final-db-snapshot-identifier {{snapshot_identifier}} --delete-automated-backups`
