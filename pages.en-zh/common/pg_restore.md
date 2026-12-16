# pg_restore

## English introduction

> Restore a PostgreSQL database from an archive file created by pg_dump.
> More information: <https://www.postgresql.org/docs/current/app-pgrestore.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Restore an archive into an existing database:

`pg_restore -d {{db_name}} {{archive_file.dump}}`

- EN (no matching Chinese example): Same as above, customize username:

`pg_restore -U {{username}} -d {{db_name}} {{archive_file.dump}}`

- EN (no matching Chinese example): Same as above, customize host and port:

`pg_restore -h {{host}} -p {{port}} -d {{db_name}} {{archive_file.dump}}`

- EN (no matching Chinese example): List database objects included in the archive:

`pg_restore --list {{archive_file.dump}}`

- EN (no matching Chinese example): Clean database objects before creating them:

`pg_restore --clean -d {{db_name}} {{archive_file.dump}}`

- EN (no matching Chinese example): Use multiple jobs to do the restoring:

`pg_restore -j {{2}} -d {{db_name}} {{archive_file.dump}}`
