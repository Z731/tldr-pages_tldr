# csvsql

## English introduction

> Generate SQL statements for a CSV file or execute those statements directly on a database.
> Included in csvkit.
> More information: <https://csvkit.readthedocs.io/en/latest/scripts/csvsql.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a `CREATE TABLE` SQL statement for a CSV file:

`csvsql {{path/to/data.csv}}`

- EN (no matching Chinese example): Import a CSV file into an SQL database:

`csvsql --insert --db "{{mysql://user:password@host/database}}" {{data.csv}}`

- EN (no matching Chinese example): Run an SQL query on a CSV file:

`csvsql --query "{{select * from 'data'}}" {{data.csv}}`
